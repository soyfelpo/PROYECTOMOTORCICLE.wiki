# Código fuente

## Estructura del proyecto

El proyecto está desarrollado en Java utilizando Maven y está organizado en paquetes.

```text
PROYECTOMOTORCICLE
├── src
│   ├── main
│   │   └── java
│   │       └── edu.unilibre
│   │           ├── Main.java
│   │           └── pq1
│   │               ├── Moto.java
│   │               ├── Espacio.java
│   │               ├── Registro.java
│   │               ├── GestorRegistros.java
│   │               ├── Pago.java
│   │               ├── Usuario.java
│   │               └── Parqueadero.java
│   └── test
│       └── java
│           └── edu.unilibre
│               └── ParqueaderoTest.java
└── pom.xml
```

---

# Main.java

Clase principal del proyecto.

```java
package edu.unilibre;

public class Main {

    public static void main(String[] args) {

    }
}
```

---

# Moto.java

Representa las motocicletas que pueden registrarse en el sistema.

```java
package edu.unilibre.pq1;

public class Moto {

    private String placa;
    private String marca;
    private String modelo;
    private boolean registrada;

    public Moto(String placa, String marca, String modelo) {
        this.placa = placa;
        this.marca = marca;
        this.modelo = modelo;
        registrada = false;
    }

    public void registrarMoto() {
        registrada = true;
        System.out.println("Moto registrada: " + placa);
    }

    public void consultarMoto() {
        System.out.println("Placa: " + placa);
        System.out.println("Marca: " + marca);
        System.out.println("Modelo: " + modelo);
    }

    public String getPlaca() {
        return placa;
    }

    public String getMarca() {
        return marca;
    }

    public String getModelo() {
        return modelo;
    }

    public boolean estaRegistrada() {
        return registrada;
    }
}
```

---

# Espacio.java

Representa los espacios disponibles del parqueadero.

```java
package edu.unilibre.pq1;

public class Espacio {

    private int numero;
    private boolean disponible;

    public Espacio(int numero, boolean disponible) {
        this.numero = numero;
        this.disponible = disponible;
    }

    public void ocupar() {
        disponible = false;
    }

    public void liberar() {
        disponible = true;
    }

    public boolean consultarDisponibilidad() {
        return disponible;
    }
}
```

---

# Registro.java

Registra la fecha de ingreso y salida de una motocicleta y permite calcular el tiempo de permanencia.

```java
package edu.unilibre.pq1;

import java.time.Duration;
import java.time.LocalDateTime;

public class Registro {

    private LocalDateTime fechaIngreso;
    private LocalDateTime fechaSalida;

    public Registro(LocalDateTime fechaIngreso) {
        this.fechaIngreso = fechaIngreso;
        this.fechaSalida = null;
    }

    public void registrarIngreso() {
        fechaIngreso = LocalDateTime.now();
    }

    public void registrarSalida() {
        fechaSalida = LocalDateTime.now();
    }

    public void registrarSalida(LocalDateTime fechaSalida) {
        this.fechaSalida = fechaSalida;
    }

    public long calcularTiempo() {
        if (fechaSalida != null) {
            Duration duracion = Duration.between(fechaIngreso, fechaSalida);
            return duracion.getSeconds() / 3600;
        }

        return 0;
    }
}
```

---

# GestorRegistros.java

Administra los registros y permite consultar el historial.

```java
package edu.unilibre.pq1;

public class GestorRegistros {

    private Registro[] registros;
    private int cantidad;

    public GestorRegistros() {
        registros = new Registro[23];
        cantidad = 0;
    }

    public void agregarRegistro(Registro registro) {
        if (cantidad < 23) {
            registros[cantidad] = registro;
            cantidad++;
        }
    }

    public void eliminarRegistro(int posicion) {
        if (posicion < cantidad) {
            registros[posicion] = null;
            cantidad--;
        }
    }

    public Registro buscarRegistro(int posicion) {
        if (posicion < cantidad) {
            return registros[posicion];
        }
        return null;
    }

    public void listarRegistros() {
        for (int i = 0; i < cantidad; i++) {
            System.out.println("Registro " + (i + 1));
            System.out.println(registros[i]);
        }
    }

    public void consultarHistorial() {
        listarRegistros();
    }
}
```

---

# Pago.java

Calcula y registra el pago realizado por el usuario.

```java
package edu.unilibre.pq1;

import java.time.LocalDateTime;

public class Pago {

    private double valor;
    private String metodoPago;
    private LocalDateTime fechaPago;

    public Pago(double valor, String metodoPago, LocalDateTime fechaPago) {
        this.valor = valor;
        this.metodoPago = metodoPago;
        this.fechaPago = fechaPago;
    }

    public double calcularValor(long horas) {
        valor = horas * 40;
        return valor;
    }

    public void registrarPago() {
        fechaPago = LocalDateTime.now();
        System.out.println("Pago realizado por " + metodoPago);
    }
}
```

---

# Usuario.java

Representa al usuario que utiliza el servicio del parqueadero.

```java
package edu.unilibre.pq1;

public class Usuario {

    private String nombre;
    private String documento;

    public Usuario(String nombre, String documento) {
        this.nombre = nombre;
        this.documento = documento;
    }

    public void solicitarServicio() {
        System.out.println("Servicio solicitado");
    }

    public void realizarPago() {
        System.out.println("Pago realizado");
    }
}
```

---

# Parqueadero.java

Administra los espacios, motocicletas, ingresos y salidas del parqueadero.

```java
package edu.unilibre.pq1;

import java.time.LocalDateTime;

public class Parqueadero {

    private String nombre;
    private int capacidad;
    private Espacio[] espacios;
    private Moto[] motos;
    private Registro[] registros;

    public Parqueadero(String nombre, int capacidad) {
        this.nombre = nombre;
        this.capacidad = capacidad;
        espacios = new Espacio[capacidad];
        motos = new Moto[capacidad];
        registros = new Registro[capacidad];

        for (int i = 0; i < capacidad; i++) {
            espacios[i] = new Espacio(i + 1, true);
        }
    }

    public Espacio buscarEspacioDisponible() {
        for (int i = 0; i < capacidad; i++) {
            if (espacios[i].consultarDisponibilidad()) {
                return espacios[i];
            }
        }
        return null;
    }

    public void consultarEspacios() {
        for (int i = 0; i < capacidad; i++) {
            if (espacios[i].consultarDisponibilidad()) {
                System.out.println("Espacio " + (i + 1) + ": Disponible");
            } else {
                System.out.println("Espacio " + (i + 1) + ": Ocupado");
            }
        }
    }

    public void consultarMotocicleta(Moto moto) {
        moto.consultarMoto();
    }

    public boolean registrarIngreso(Moto moto) {
        if (!moto.estaRegistrada()) {
            System.out.println("La moto no esta registrada");
            return false;
        }

        for (int i = 0; i < capacidad; i++) {
            if (motos[i] != null) {
                if (motos[i].getPlaca().equals(moto.getPlaca())) {
                    System.out.println("La moto ya esta registrada en el parqueadero");
                    return false;
                }
            }
        }

        Espacio espacio = buscarEspacioDisponible();

        if (espacio != null) {
            espacio.ocupar();

            for (int i = 0; i < capacidad; i++) {
                if (motos[i] == null) {
                    motos[i] = moto;
                    registros[i] = new Registro(LocalDateTime.now());
                    System.out.println("Moto ingresada correctamente");
                    return true;
                }
            }
        }

        System.out.println("No hay espacios disponibles");
        return false;
    }

    public boolean registrarSalida(Moto moto) {
        for (int i = 0; i < capacidad; i++) {
            if (motos[i] != null) {
                if (motos[i].getPlaca().equals(moto.getPlaca())) {
                    registros[i].registrarSalida();
                    motos[i] = null;
                    espacios[i].liberar();
                    System.out.println("Moto retirada correctamente");
                    return true;
                }
            }
        }

        System.out.println("La moto no se encuentra en el parqueadero");
        return false;
    }
}
```

---

# ParqueaderoTest.java

Contiene las pruebas realizadas para comprobar el funcionamiento del sistema.

## TEST 1 - Ingreso de moto registrada

Comprueba que una motocicleta registrada pueda ingresar al parqueadero.

## TEST 2 - Evitar ingreso duplicado

Comprueba que una motocicleta que ya está dentro del parqueadero no pueda ingresar nuevamente.

## TEST 3 - Moto no registrada

Comprueba que una motocicleta que no ha sido registrada no pueda ingresar.

## TEST 4 - Capacidad máxima

Comprueba que el parqueadero permita como máximo 23 motocicletas.

## TEST 5 - Salida de motocicleta

Comprueba que una motocicleta pueda salir y que su espacio quede disponible.

## TEST 6 - Cálculo del tiempo

Comprueba el cálculo del tiempo de permanencia utilizando `LocalDateTime`.

## TEST 7 - Cálculo del pago

Comprueba el cálculo del valor del servicio a $40 por hora.

## TEST 8 - Registro del pago

Comprueba que se pueda registrar el método de pago.

## TEST 9 - Guardar historial

Comprueba que un registro pueda ser agregado y consultado.

## TEST 10 - Consultar espacios

Comprueba que los espacios del parqueadero puedan ser consultados.

## TEST 11 - Consultar motocicleta

Comprueba que los datos de una motocicleta puedan ser consultados.

## TEST 12 - Listar historial

Comprueba que los registros almacenados puedan ser listados.

### Resultado de las pruebas

Todos los tests realizados fueron ejecutados correctamente:

| Prueba | Resultado |
|---|---|
| TEST 1 | Correcto |
| TEST 2 | Correcto |
| TEST 3 | Correcto |
| TEST 4 | Correcto |
| TEST 5 | Correcto |
| TEST 6 | Correcto |
| TEST 7 | Correcto |
| TEST 8 | Correcto |
| TEST 9 | Correcto |
| TEST 10 | Correcto |
| TEST 11 | Correcto |
| TEST 12 | Correcto |