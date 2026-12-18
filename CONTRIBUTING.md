# 🤝 Guia de Contribucion

Gracias por querer contribuir al Banco de Examenes de la AECCI. Este archivo explica como hacerlo paso a paso.

No es necesario ser experto en Git, si es preferible se pueden enviar los archivos por correo y se suben manualmente.

---

## ¿Que se puede contribuir?

| Permitido | No permitido |
|---|---|
| Examenes de ciclos anteriores | Material con derechos de autor (libros, articulos pagos) |
| Apuntes y resumenes propios | Soluciones de tareas o proyectos en curso |
| Diapositivas de cursos | Informacion personal de estudiantes o profesores |
| Proyectos y enunciados de ciclos pasados | Material de ciclos que aun no han finalizado |
| Quices y evaluaciones anteriores | Archivos ejecutables o con contenido malicioso |

---

## Estructura del repositorio

Los cursos estan organizados de la siguiente manera:

```
Año_<X>
  └── Ciclo_<X>
     └── <nombre_curso>_<CODIGO>
```

**Ejemplo:**
```
Año_1
 └── Ciclo_1
    ├── introduccion_a_la_computacion_CI0110
    └── introduccion_a_la_matematica_para_computacion_MA0291
```

### Nombre de la carpeta del curso

- El nombre del curso va **en minusculas**, con palabras separadas por guion bajo `_` y **sin tildes ni ñ** (`diseno`, no `Diseño`).
- Al final va el codigo del curso **en mayusculas y sin guion**: `CI0112`, no `ci0112` ni `CI-0112`.
- Ejemplos: `programacion_i_CI0112`, `ecuaciones_diferenciales_MA1005`.
- Usa la carpeta del curso que ya existe; no crees una nueva con otro nombre.
- Las carpetas que empiezan con `X_` (por ejemplo `X_sistemas_operativos_CI0122`) son cursos que aun no tienen material. Podes agregar archivos ahi; al revisar el Pull Request se quita el prefijo `X_`.

### Cursos optativos

Los cursos optativos tienen sus propias carpetas en la raiz del repositorio, fuera de `Año_<X>`:

```
Optativas_Generales/                                   <- aqui va el material
 └── computacion_en_la_nube_CI0159/
Enfasis_Ciencias_Computacion_Optativas/                <- solo enlaces
Enfasis_Ingenieria_Software_Optativas/                 <- solo enlaces
Enfasis_Ingenieria_Tecnologias_Informacion_Optativas/  <- solo enlaces
 └── computacion_en_la_nube_CI0159 -> ../Optativas_Generales/computacion_en_la_nube_CI0159
```

- El material de un optativo se agrega en **`Optativas_Generales/<nombre_curso>_<CODIGO>/`**, con la misma estructura de semestres que los demas cursos.
- Las carpetas `Enfasis_*_Optativas/` solo contienen **enlaces** (symlinks) a `Optativas_Generales/`, para que el mismo curso aparezca en cada enfasis sin duplicar archivos. **No agregues archivos dentro de `Enfasis_*`**; con agregarlos en `Optativas_Generales/` ya aparecen en todos los enfasis.
- Si un optativo tambien es parte de la malla (por ejemplo `computabilidad_y_complejidad_CI0124`), su material vive en la carpeta de `Año_<X>/Ciclo_<X>/` y `Optativas_Generales/` solo tiene un enlace hacia ella. En ese caso, agrega los archivos en la carpeta de `Año_<X>`.
- En Windows, Git puede mostrar estos enlaces como archivos de texto o como borrados. No los modifiques ni los incluyas en tu commit: agrega solo tus archivos (`git add <ruta>`), no `git add .`.

### Organizacion de los archivos

Dentro de cada curso, los **archivos** estan organizados por semestre (`<AAAA>_Semestre_<I|II|III>`) de la siguiente manera:


Ruta ejemplo: `Año_1/Ciclo_2/programacion_i_CI0112/2025_Semestre_I/`
```
2025_Semestre_I/
├── Carta_al_Estudiante_CI0112_I_2025.pdf
├── 01_Material/
│   ├── Tema_01_Punteros.pdf
│   ├── Tema_02_Memoria_Dinamica.pdf
│   └── Tema_03_Estructuras.pdf
├── 02_Quices/
│   ├── Quiz_1_Enunciado.pdf
│   ├── Quiz_2_Enunciado.pdf
│   └── Quiz_3_Enunciado.pdf
└── 03_Examenes_Enunciados/
    ├── Parcial_1_Enunciado.pdf
    ├── Parcial_2_Enunciado.pdf
    └── Final_Enunciado.pdf
```

**Tipos de archivo sugeridos para el nombre:**
- `examen_` -- examenes y quices
- `apuntes_` -- apuntes y resumenes
- `slides_` -- diapositivas
- `proyecto_` -- enunciados de proyectos
- `practica_` -- ejercicios de practica

---

## 🚀 Como contribuir

### Opcion A -- Por correo electronico (más facil)

Si no usas Git o preferis una forma mas directa, envia tus archivos a:

**esteban.baires@ucr.ac.cr**

Incluye en el correo:
- El nombre del curso y su codigo (ej: CI-1310 Bases de Datos)
- El año y ciclo al que pertenece el material (ej: 2024 I Ciclo)
- Una breve descripcion de lo que estas enviando
- Los archivos adjuntos en **formato PDF** de preferencia

---

### Opcion B -- Via GitHub Issue (sin Git)

Si no sabes usar Git todavia, abri un [Issue](../../issues) con:
- El curso al que pertenece el material
- El anio y ciclo
- Una descripcion de lo que queres subir

---

### Opcion C -- Pull Request (recomendado para usuarios de Git)

1. **Hacer un fork** de este repositorio usando el boton "Fork" en GitHub

2. **Clonar tu fork** en tu computadora:
   ```bash
   git clone https://github.com/<tu-usuario>/banco_examenes.git
   ```

3. **Crea una rama** con un nombre descriptivo:
   ```bash
   git checkout -b agregar/CI-1310-examen-2024-I
   ```

4. **Agrega tus archivos** en la carpeta correspondiente segun la estructura del repositorio

5. **Hace commit** de tus cambios:
   ```bash
   git add "<ruta_del_curso>/2024_Semestre_I/"   # solo tus archivos, no "git add ."
   git commit -m "Agrega examen parcial 1 de CI-1310 - 2024 I ciclo"
   ```

6. **Subi tu rama** a tu fork:
   ```bash
   git push origin agregar/CI-1310-examen-2024-I
   ```

7. **Abri un Pull Request** desde tu fork hacia la rama `master` de este repositorio

---

## ¿Que pasa despues?

1. Un mantenedor del repositorio revisara la contribucion
2. Si todo esta en orden, se aprobará y se unirá a `master`
3. Una vez mergeado, **el CI/CD lo despliega automáticamente** en un par de minutos -- no hace falta hacer nada más

El proceso puede de revisión puede tardar algunos dias dependiendo de la disponibilidad.

---

## Buenas practicas

- Usar nombres de archivo descriptivos y sin espacios (usar guiones bajos `_`)
- Preferibles archivos en formato **PDF** para mayor compatibilidad
- Si el archivo tiene soluciones, indicarlo en el nombre: `examen_parcial1_con_soluciones.pdf`
- Un Pull Request por curso o tema es mas facil de revisar que uno con muchos archivos mezclados

---

## ❓ Preguntas frecuentes

**¿Puedo subir material de un profesor sin su permiso?**
Si el material fue distribuido publicamente durante el curso (por ejemplo, en un aula virtual), generalmente esta bien. Si tenes dudas, pregunta antes de subir.

**¿Puedo subir materiales de cursos fuera de la ECCI?**
Por ahora el archivo esta enfocado en la ECCI-UCR. Abri un Issue si queres discutirlo.

**¿Que hago si subi algo por error?**
Abri un Issue indicando que archivo queres remover y lo atenderemos a la brevedad. O envia un correo a esteban.baires@ucr.ac.cr.

---

*¿Tenes preguntas que no estan aqui? Abri un [Issue](../../issues) o escribe a esteban.baires@ucr.ac.cr*
