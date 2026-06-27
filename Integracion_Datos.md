# Actividad de Laboratorio: Interoperabilidad y Carga Masiva de Datos

## Parte 1: Evaluación Conceptual y Buenas Prácticas

### Formatos de Intercambio
| Formato | Ventajas | Desventajas |
|---|---|---|
| **CSV** | Formato ligero, muy rápido de procesar, fácil de leer y altamente compatible con herramientas de análisis de datos u hojas de cálculo. | No soporta estructuras jerárquicas o datos anidados. Carece de metadatos o tipado estricto (todo es texto). Los delimitadores pueden causar conflictos si forman parte del contenido de las columnas. |
| **XML** | Soporta estructuras de datos complejas y altamente jerárquicas. Permite la validación estricta de la estructura y tipos de datos mediante el uso de esquemas (XSD). | Es un formato muy "verboso" por sus etiquetas de apertura y cierre, lo que aumenta el peso del archivo. Consume mayor cantidad de memoria y recursos de CPU para ser parseado. |

### 1. Diferenciación de Procesos
Utilizando la librería nativa `System.Text.Json`, la diferencia técnica es la siguiente:
* **Serialización:** Es el proceso de convertir un objeto en memoria de C# hacia una cadena o secuencia de bytes en formato JSON para que pueda ser transmitido por red o almacenado en disco (`JsonSerializer.Serialize()`).
* **Deserialización:** Es el proceso inverso, donde se toma una carga útil (payload) entrante en formato JSON y se transforma de vuelta a una instancia válida de un objeto u objetos estructurados en la memoria de C# (`JsonSerializer.Deserialize()`).

### 2. El Antipatrón del Rendimiento ("N+1")
El antipatrón "N+1" en la lectura de archivos masivos se da cuando, por cada línea (N) que se lee del archivo, se ejecuta una llamada individual hacia la base de datos para insertar el registro (más 1 de inicialización). Si el archivo tiene miles de líneas, el servidor de base de datos colapsará por la saturación de miles de transacciones de E/S.
* **Estrategia de optimización (Batching):** Se debe leer el archivo y almacenar los registros temporalmente en una lista intermedia. Posteriormente, se envía todo el lote de registros a la base de datos de una sola vez (o en "chunks" definidos, por ejemplo, cada 1000 registros), reduciendo las llamadas a la base de datos a unas pocas o incluso a una sola.

---

## Parte 2: Implementación Práctica en C#

### Desafío 1: Consumo de Endpoints y Deserialización

```csharp
using System;
using System.Net.Http;
using System.Text.Json;
using System.Threading.Tasks;
using System.Collections.Generic;

public class ConectividadService
{
    private readonly HttpClient _httpClient;

    public ConectividadService(HttpClient httpClient)
    {
        _httpClient = httpClient;
    }

    public async Task<List<Alumno>> ObtenerAlumnosAsync()
    {
        try
        {
            // Petición GET a la URL solicitada
            var response = await _httpClient.GetAsync("[https://api.usac.edu/v1/alumnos](https://api.usac.edu/v1/alumnos)");
            
            // Validación del código de estado HTTP
            response.EnsureSuccessStatusCode();

            var jsonPayload = await response.Content.ReadAsStringAsync();

            // Configuración para ignorar mayúsculas y minúsculas en el mapeo de propiedades
            var options = new JsonSerializerOptions
            {
                PropertyNameCaseInsensitive = true
            };

            // Deserialización a una lista de objetos de tipo Alumno
            var alumnos = JsonSerializer.Deserialize<List<Alumno>>(jsonPayload, options);

            return alumnos;
        }
        catch (HttpRequestException ex)
        {
            Console.WriteLine($"Error de solicitud HTTP: {ex.Message}");
            throw;
        }
        catch (JsonException ex)
        {
            Console.WriteLine($"Error al deserializar el JSON: {ex.Message}");
            throw;
        }
        catch (Exception ex)
        {
            Console.WriteLine($"Ocurrió un error inesperado: {ex.Message}");
            throw;
        }
    }
}
###Desafio "2"
using System.IO;
using System.Collections.Generic;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Http;

[ApiController]
[Route("api/[controller]")]
public class ArchivosController : ControllerBase
{
    private readonly ApplicationDbContext _context;

    public ArchivosController(ApplicationDbContext context)
    {
        _context = context;
    }

    [HttpPost("carga-masiva")]
    public async Task<IActionResult> CargarArchivoMasivo(IFormFile archivo)
    {
        if (archivo == null || archivo.Length == 0)
        {
            return BadRequest("Archivo no válido.");
        }

        // Lista intermedia para optimización por lotes (Batching)
        var alumnosBatch = new List<Alumno>();

        // Uso de StreamReader de forma asíncrona para no saturar la RAM
        using (var stream = archivo.OpenReadStream())
        using (var reader = new StreamReader(stream))
        {
            string line;
            while ((line = await reader.ReadLineAsync()) != null)
            {
                var datos = line.Split(',');

                if (datos.Length >= 2)
                {
                    alumnosBatch.Add(new Alumno
                    {
                        Carne = datos[0].Trim(),
                        Nombre = datos[1].Trim()
                    });
                }
            }
        }

        // Inserción en bloque
        _context.Alumnos.AddRange(alumnosBatch);
        
        // Única llamada para guardar los cambios
        await _context.SaveChangesAsync();

        return Ok(new { Mensaje = "Carga masiva completada con éxito." });
    }
}

#Referencias