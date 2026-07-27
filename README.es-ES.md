[ApiTracer](https://github.com/hasherezade/MyPinTools/tree/master/ApiTracer) Pin tool para la versión 3.6 de Pin

La idea de instrumentar funciones de API a partir de un archivo de formato de argumentos y el archivo en sí (apiargs.txt) está tomada de [pinlog](https://github.com/int0/pinlog). Esta característica está disponible únicamente para ejecutables x86 de 32 bits; el comportamiento de la herramienta en x86 de 64 bits es desconocido (/seguramente se cerrará inesperadamente).

## Problemas actuales

La función `GetProcAddress` provoca que la herramienta falle en algunas llamadas, especialmente en ejecutables de interfaz gráfica (GUI).
