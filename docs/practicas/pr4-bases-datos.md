---
title: Práctica 4 - Bases de Datos (Firestore + Flask)
parent: Prácticas
nav_order: 4
---

# Práctica: Lectura y escritura de sensores con Firestore

**Integrantes:** Sebastian de Jesus Enguilo Ruiz · Jose Adrian Bazaldua Huerta  
*Universidad Iberoamericana CDMX*

## Objetivo

Implementar y comprobar una API REST con Flask que consulte y agregue sensores en Cloud Firestore. La práctica expone un inventario mediante el recurso `/inventario`: una petición GET lo lee y una petición POST incorpora un nuevo registro a la colección `sensores`.

## Fundamento

REST organiza una API alrededor de recursos accesibles mediante URL y métodos HTTP. En este caso, `GET /inventario` solicita la representación actual del inventario y recibe un arreglo JSON; `POST /inventario` envía un objeto JSON para crear un registro y recibe una confirmación. La separación entre método, ruta y cuerpo de la petición permite que otro programa, una interfaz web o un dispositivo usen el mismo servicio sin conocer la implementación de la base de datos.

Cloud Firestore es una base de datos NoSQL en la nube. En lugar de tablas y filas con un esquema fijo, organiza datos en colecciones de documentos. La colección `sensores` almacena en esta práctica documentos con los campos `nombre`, `tipo` y `cantidad`; cada documento representa un elemento del inventario.

No se usa una base SQL local porque el propósito es conectar la aplicación con almacenamiento remoto administrado y comprobar el acceso desde Flask. Una base local requeriría administrar el archivo, el servidor o las conexiones en cada equipo y no mostraría la integración con la nube. Firestore permite que el inventario persista fuera del proceso de Flask y que el servicio lo consulte mediante el SDK de Firebase.

## Preparación

1. Crear proyecto en [Firebase Console](https://console.firebase.google.com).
2. Habilitar **Firestore Database** en modo de prueba.
3. Ir a **Project settings → Service accounts → Generate new private key**.
4. Descargar el JSON y guardarlo como `serviceAccountKey.json` (no subir a GitHub).

## Código (`app.py`)

El archivo siguiente corresponde a `practicas/pr4_basesDatos/app.py`. Primero crea el cliente autenticado de Firestore; después, ambos endpoints trabajan sobre la colección `sensores`.

```python
import firebase_admin
from firebase_admin import credentials, firestore
from flask import Flask, request, jsonify

cred = credentials.Certificate("serviceAccountKey.json")
firebase_admin.initialize_app(cred)
db = firestore.client()

app = Flask(__name__)

@app.route('/inventario', methods=['GET'])
def get_inventario():
    docs = db.collection('sensores').stream()
    inventario = [doc.to_dict() for doc in docs]
    return jsonify(inventario), 200

@app.route('/inventario', methods=['POST'])
def post_inventario():
    data = request.json
    db.collection('sensores').add({
        'nombre': data.get('nombre'),
        'tipo': data.get('tipo'),
        'cantidad': data.get('cantidad')
    })
    return jsonify({"status": "ok"}), 201

if __name__ == '__main__':
    app.run(debug=True, port=5000)
```

## Ejecución

Desde `practicas/pr4_basesDatos`, instalar las dependencias e iniciar el servidor:

```bash
pip install Flask firebase-admin
python app.py
```

Flask queda disponible localmente en el puerto `5000`. Las peticiones y respuestas usan JSON; el encabezado `Content-Type: application/json` identifica el formato del cuerpo enviado en el POST.

### Parte A – GET

Abrir `http://127.0.0.1:5000/inventario`. Tras crear el documento inicial, el servidor responde con estado HTTP `200` y el inventario:

```json
[
  {
    "nombre": "MPU-6050",
    "tipo": "IMU",
    "cantidad": 5
  }
]
```

### Parte B – POST

```bash
curl -X POST http://127.0.0.1:5000/inventario \
  -H "Content-Type: application/json" \
  -d '{"nombre":"DHT22","tipo":"Temperatura","cantidad":3}'
```

La respuesta es `{"status": "ok"}` con estado HTTP `201`, que indica la creación del registro. Al recargar el GET aparece el nuevo sensor.

## Resultados y evidencia

![Servidor Flask para el inventario]({{ '/assets/practicas/pr4-firestore-flask.png' | relative_url }})

La captura muestra la consulta local en `127.0.0.1:5000/inventario` y el arreglo JSON devuelto por Flask. El inventario visible contiene los sensores MPU-6050, de tipo IMU y cantidad 5, y DHT22, de tipo Temperatura y cantidad 3. Con ello se evidencia que el servicio entrega el inventario para su consulta después de la escritura.

## Análisis

La API funciona como fachada entre los componentes de un sistema ciberfísico y el almacenamiento en la nube. Un dispositivo o aplicación no necesita usar directamente las credenciales ni las operaciones del SDK de Firestore: solicita o envía datos a `/inventario`, mientras Flask concentra la comunicación con la colección. Este límite reduce el acoplamiento entre el productor o consumidor del dato y el proveedor de almacenamiento; por ejemplo, podría cambiar la interfaz cliente sin reescribir el acceso a la base de datos.

Frente a la práctica 3, el papel de los datos es distinto. MQTT transporta eventos de telemetría cuando ocurren mediante publicación y suscripción; Firestore conserva información para que pueda ser consultada más tarde. Ambos mecanismos pueden complementarse: un flujo MQTT puede comunicar una medición y una aplicación puede persistir los datos o el inventario mediante una API como esta.

La implementación es deliberadamente mínima y no está preparada para producción. Firestore se habilita con reglas de prueba y el archivo `serviceAccountKey.json` no debe subirse al repositorio, pues contiene credenciales de acceso. Tampoco hay autenticación o autorización de usuarios en la API, validación de los campos recibidos ni integración MQTT. Estos elementos deben añadirse antes de exponer el servicio fuera de un entorno controlado.

## Conclusiones

Se implementó una API REST local con Flask que lee la colección `sensores` de Cloud Firestore mediante GET y agrega documentos mediante POST. La respuesta JSON y la captura verifican la consulta del inventario tras incorporar el sensor DHT22, mientras que los estados `200` y `201` distinguen la lectura de la creación.

La práctica muestra que una API puede desacoplar aplicaciones y dispositivos del servicio de base de datos, dejando a Flask como punto de acceso controlado a la nube. Firestore aporta persistencia para información que debe recuperarse posteriormente; MQTT, visto en la práctica anterior, aporta comunicación basada en eventos. Una solución ciberfísica completa puede usar ambos, pero necesita incorporar credenciales protegidas, reglas seguras, autenticación y validación antes de operar con usuarios o dispositivos reales.
