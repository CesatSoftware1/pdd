# Antipatrón: Exposición del estado interno en el Builder
## Dominio: Computadoras de Escritorio
## Diaz Romero Lorenzo Antonio No.20212398

## 1. Identificación de Problemas
Situación
El ComputerBuilder tiene variables internas que el cliente puede modificar directamente. El estado de la construcción de la computadora no está encapsulado, lo que rompe el control sobre cómo se ensambla el objeto final.

Problemas detectados
Violación del encapsulamiento: El cliente puede acceder y modificar directamente los atributos de la construcción (cpu, ram, gpu), en lugar de usar los métodos definidos para ello. Esto puede llevar a un estado inconsistente o no válido de la Computadora.

Ruptura de la inmutabilidad: El Builder no puede garantizar que el objeto construido sea consistente, ya que el estado puede ser alterado en cualquier momento por el cliente.

Falta de control centralizado: La clase ComputerBuilder pierde su propósito de orquestar la construcción, dejando la lógica de ensamblaje dispersa y susceptible a errores manuales.

Codigo Ejemplo
```C#
public class Computer
{
    public string CPU { get; }
    public string RAM { get; }
    public string GPU { get; }

    public Computer(string cpu, string ram, string gpu)
    {
        CPU = cpu;
        RAM = ram;
        GPU = gpu;
    }
}

public class ComputerBuilder
{
    // Variables públicas que exponen el estado interno
    public string cpu;
    public string ram;
    public string gpu;
    
    // El cliente puede modificar esto directamente
    public void Build() 
    {
        // Lógica de construcción
    }
}

// Uso → antipatrón
var builder = new ComputerBuilder();
builder.cpu = "Intel i9"; // Acceso directo al estado interno
builder.ram = "32GB";
builder.gpu = "RTX 4080";

var pc = new Computer(builder.cpu, builder.ram, builder.gpu);
```


## 2. Aplicación correcta del patrón
### Solución aplicada
* Encapsular las variables internas del Builder haciéndolas privadas.

* Proporcionar métodos públicos (WithCPU, WithRAM, WithGPU) que son el único medio para modificar el estado de la construcción.

* Asegurar que el método Build() devuelva un objeto completo y válido.

```C#
public class Computer
{
    public string CPU { get; }
    public string RAM { get; }
    public string GPU { get; }

    public Computer(string cpu, string ram, string gpu)
    {
        CPU = cpu;
        RAM = ram;
        GPU = gpu;
    }
}

public class ComputerBuilder
{
    private string _cpu;
    private string _ram;
    private string _gpu;
    
    public ComputerBuilder WithCPU(string cpu)
    {
        _cpu = cpu;
        return this;
    }
    
    public ComputerBuilder WithRAM(string ram)
    {
        _ram = ram;
        return this;
    }

    public ComputerBuilder WithGPU(string gpu)
    {
        _gpu = gpu;
        return this;
    }

    public Computer Build()
    {
        // Opcionalmente, agregar validación antes de la construcción
        if (string.IsNullOrEmpty(_cpu) || string.IsNullOrEmpty(_ram) || string.IsNullOrEmpty(_gpu))
        {
            throw new InvalidOperationException("Faltan componentes para construir la computadora.");
        }
        
        return new Computer(_cpu, _ram, _gpu);
    }
}
```

## 3. Justificación técnica
1. Consistencia por construcción: La Computadora solo se puede crear si se cumplen todas las condiciones, previniendo la existencia de un objeto en un estado inválido.

2. Encapsulamiento: La lógica de ensamblaje está completamente contenida en el Builder. El cliente solo interactúa con la interfaz pública (With...()) sin conocer los detalles de implementación.

3. Separación de responsabilidades: El Builder se enfoca en la orquestación, mientras que la clase Computer se encarga de modelar el objeto.

4. Testabilidad: Las pruebas se simplifican porque solo hay que validar que los métodos del Builder funcionan correctamente y que el método Build() maneja los casos de error.
