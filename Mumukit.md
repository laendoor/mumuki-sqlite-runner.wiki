# Hooking Mumukit

[Mumukit](https://github.com/mumuki/mumukit) es un framework permite construir Mumuki-Runners extendiendo
determinados _Hooks_.

/mumukit-2.7.0/lib/mumukit/server/test_server.rb
class Mumukit::Server::TestServer
def compile_and_run(hook, request)
    compilation = hook.compile(preprocess request)
    hook.run!(compilation)
  end

## Templates

Permiten definir el comportamiento del _request_ recibido mediante _Template Method Pattern_.

### File Hook

Establece que la solicitud será ejecutada mediante un comando que reciba un archivo de texto. Permite configurar el comando a correr, la extensión del archivo, su estructura y el como procesar y retornar el resultado de la ejecución.

Ejemplo de uso:

```ruby
class SqliteTestHook < Mumukit::Templates::FileHook
  # ... your code ...
end
```

#### Métodos a implementar

##### `compile_file_content(request)`

El `FileHook` requiere que el `request` recibido sea transformado a un archivo, con lo cual
es necesario programar este método para que el _hook_ funcione.
 
```ruby
##
# Transform exercise request into string to be runner as file
#
# request = struct
#   content: Student code solution
#   extra  : Teacher code to be runner before student solution
#   test   : Teacher testing code to validate student solution
#
# return string
def compile_file_content(request)
  # your code ...
end
```
 

##### `command_line(filename)`

Debe describir el comando a ser ejecutado por el runner:

```ruby
# Example
def command_line(filename)
  "runsql #{filename}"
end
```

##### `run_file!`

Debe definir la manera en la que se va a ejecutar el template sobre algún ambiente.

Mumuki provee dos _Mixins_ para establecer la ejecución: `WithIsolatedEnvironment` y `WithEmbeddedEnvironment`.

En lugar de programar el método se puede agregar alguno de estos ambiente mediante el método de clase
`isolated(value=true)`.

##### (optional) `tempfile_extension`

Establece la extensión del archivo. Si no se implementa, los archivos generados serán archivos sin extensión:

```ruby
# Example
def tempfile_extension
  '.sql'
end
```