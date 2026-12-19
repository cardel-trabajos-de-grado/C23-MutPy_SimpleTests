# MutPy_SimpleTests

Ejemplos básicos de pruebas de mutación con MutPy.

| | |
|---|---|
| Trabajo de grado | Detección de vulnerabilidades de la configuración de seguridad en aplicaciones Flask mediante el uso de pruebas de mutación |
| Autores | Harold Andrés Montaño Hurtado y Juan Steban Veloza Guevara |
| Director | Carlos Andrés Delgado Saavedra |
| Universidad y programa | Universidad del Valle, sede Tuluá. Ingeniería de Sistemas |
| Año | 2025 |
| Repositorios del trabajo | [cors_cfg_security](https://github.com/cardel-trabajos-de-grado/C23-cors_cfg_security) (generador de mutantes), [Prueba2](https://github.com/cardel-trabajos-de-grado/C23-Prueba2) (caso de estudio que cita el documento), [DemoTG](https://github.com/cardel-trabajos-de-grado/C23-DemoTG) (aplicación Flask con base de datos), [EJ_FlaskAPP](https://github.com/cardel-trabajos-de-grado/C23-EJ_FlaskAPP) (ejemplo de Flask), [MutPy_ej](https://github.com/cardel-trabajos-de-grado/C23-MutPy_ej) y [MutPy_SimpleTests](https://github.com/cardel-trabajos-de-grado/C23-MutPy_SimpleTests) (ejemplos con MutPy), [Pdf_TG](https://github.com/cardel-trabajos-de-grado/C23-Pdf_TG) (comparación de metodologías) |
| Repositorio original | [HaroldMontanoHurtado/MutPy_SimpleTests](https://github.com/HaroldMontanoHurtado/MutPy_SimpleTests) |
| Versión en línea | https://cardel-trabajos-de-grado.github.io/C23-configuracion-web/ |

## De qué trata

Es el ejercicio más pequeño con MutPy dentro del trabajo, de marzo de 2024: una función y una prueba. MutPy_ej continúa con un caso más grande. La herramienta final no usa MutPy: los autores escribieron sus propios operadores, que están en cors_cfg_security.

## Cómo funciona

`calculator.py` define `mul(a, b)`, que calcula `a ** b`, una potencia. La prueba solo comprueba que `mul(2, 2)` sea 4. Como 2 por 2 y 2 al cuadrado dan lo mismo, esa prueba pasa con el producto y con la potencia, y un mutante que cambie un operador por el otro sobreviviría. El repositorio no aclara si la potencia se escribió a propósito.

| Archivo | Contenido |
|---|---|
| `calculator.py` | Función que se prueba |
| `test/test_calculator.py` | Prueba con unittest |
| `calculator.cfg` | Opciones para MutPy |

## Cómo ejecutarlo

Los pasos salen del código y no se volvieron a probar. Se necesita Python con MutPy instalado.

```bash
python -m unittest test/test_calculator.py
mut.py --target calculator.py --unit-test test/test_calculator.py --show-mutants --colored-output
```

## Licencia

El repositorio no declara licencia.
