Se me estaba presentando el error al cargar la pagina:
2021-08-11T05:14:04.360841+00:00 heroku[router]: at=error code=H14 desc="No web processes running" method=GET path="/" host=appgasqui2021.herokuapp.com request_id=54775a2e-a264-434e-84a2-744af866e4ce fwd="181.199.40.201" dyno= connect= service= status=503 bytes= protocol=https
2021-08-11T05:14:04.538157+00:00 heroku[router]: at=error code=H14 desc="No web processes running" method=GET path="/favicon.ico" host=appgasqui2021.herokuapp.com request_id=a58834b2-7558-450a-a980-ba8e053b1407 fwd="181.199.40.201" dyno= connect= service= status=503 bytes= protocol=https
2021-08-11T06:23:15.467379+00:00 heroku[router]: at=error code=H14 desc="No web processes running" method=GET path="/" host=appgasqui2021.herokuapp.com request_id=983b7b40-e330-4daa-a731-5de843a08e8e fwd="181.199.40.201" dyno= connect= service= status=503 bytes= protocol=https
2021-08-11T06:23:16.349292+00:00 heroku[router]: at=error code=****H14**** desc="No web processes running" method=GET path="/favicon.ico" host=appgasqui2021.herokuapp.com request_id=ca692540-442f-4d41-83d0-13d8bccc464f fwd="181.199.40.201" dyno= connect= service= status=503 bytes= protocol=https
2021-08-11T06:25:27.005129+00:00 heroku[router]: at=error code=H14 desc="No web processes running" method=GET path="/" host=appgasqui2021.herokuapp.com request_id=6a03e9e3-9a5d-459c-98aa-6c7df5fa235f fwd="181.199.40.201" dyno= connect= service= status=503 bytes= protocol=https
2021-08-11T06:25:27.227027+00:00 heroku[router]: at=error code=H14 desc="No web processes running" method=GET path="/favicon.ico" host=appgasqui2021.herokuapp.com request_id=fb80dd08-d787-4bfe-9dfb-52c33767b2e2 fwd="181.199.40.201" dyno= connect= service= status=503 bytes= protocol=https

Donde esto se debió a que no tenía el archivo Procfile con el siguiente contenido:
web: gunicorn app:app

Agregué el archivo y al volver a enviar a publicar ya me cargó la página.
En heroku se agregó en la sección resources los free dynos:
web gunicorn app:app
