# Git

## Workflow

1. Existen dos branches permanentes:
master: es el branch de producción que contiene el último release. No se agregarán cambios a él sino hasta el final del sprint.
development: es el branch en donde todos los cambios serán agregados durante el sprint.

2. Por cada tarea se deberá crear un branch, cuyo nombre tendrá el siguiente formato: issue-numero-funcionalidad. Esto permitirá que cada desarrollador pueda trabajar en forma independiente sin afectar el trabajo de los demás, además se reducirá el riesgo de integrar bugs y errores a development.

3. En el caso de que exista una relación de dependencia entre tareas, se deberá hacer un branch para la tarea dependiente a partir del branch independiente.

4. Una vez que se haya terminado un feature y este haya pasado el testeo se podrá realizar el merge con development. Estos branches serán eliminados al final del sprint, para evitar la pérdida del historial en el caso de que se encuentren bugs que obliguen la reapertura de la tarea.

5. El último día del sprint se integrarán los cambios realizados en development al master (una vez que hayan pasado todos los tests) y se eliminarán los branches secundarios.

6. Habrá una persona por proyecto encargada de hacer los builds así como también será la única persona autorizada a hacer push a los branches master y development.

7. Los demás developers solo harán push a sus respectivos branches y cuando la tarea/issue/fix esté terminada en el branch harán un Pull request del branch correspondiente a development. Esto es básicamente solo un aviso para el que mantiene el master y development que hay cambios listos para hacer merge.

8. El que mantiene descarga los cambios, hará un merge localmente y probará que todo esté bien, de ser así hará push a development.

9. Los desarrolladores periódicamente deben hacer merge del branch development al branch en el que está trabajando para tener los últimos cambios integrados a development.

## Pull, Push, Checkout

Para saber en que branch estas:

```console
git branch
```

Para cambiarse a un branch:

```console
git checkout nombre_del_branch
```

Para actualizar branch (deben estar en el branch):

```console
git pull
```

Para subir cambios al branch (sube solo al branch en el que estan):

```console
git push
```

Para crear un nuevo branch:

```console
git checkout -b nombre_del_nuevo_branch
```

## Stash
A veces tenemos cambios locales y queremos hacer pull pero no se puede porque pueden haber conflictos. Para no revertir estos cambios locales necesarios (ej.: credenciales en el database.yml) se puede usar el siguiente comando antes de hacer pull:

```console
git stash
```

Esto lo que hace es de alguna forma "esconder" los cambios locales que tenes. Luego haces el pull y para volver a ver los cambios que tenias antes haces:

```console
git stash apply
```

## Merge

Supongamos que van a continuar trabajando en un tarea y necesitan incluir los cambios agregados al branch development. Deben de hacer un merge de development a su branch en el que estan trabajando.

Primero se van a development y hacen pull:

```console
git checkout development
git pull
```
      
Luego vuelven a su branch:

```console
git checkout nombre_del_branch
```

Hacen el merge de development (incluir los cambios de development al actual branch):

```console
git merge development
```

Su branch ya debe estar actualizado con los ultimos cambios de development. Puede haber un paso extra si hay conflictos explicados en la siguiente seccion.

Dependiendo de los cambios incluidos a veces git automaticamente crea un commit que contiene estos cambios. Asi que podes ver un commit que diga algo asi como: "Merge branch development into nombre_del_branch".

## Conflictos

Al hacer pull o merge podemos tener conflictos. En consola van a ver un mensaje indicando que no termino la operacion por ese motivo. Para ver las lista de archivos que tienen conflicto:

```console
git status
```

Luego editan los archivos solucionando los conflictos, guardan y hacen `git add archivo`. Luego de solucionar conflictos de todos los archivos correspondientes:

```console
git commit
```

Y git va a crear un commit especificando estos conflictos y ya esta todo listo para trabajar.