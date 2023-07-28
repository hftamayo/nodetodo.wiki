middlewares:
1. la rutina del catch 500, es igual para todos los metodos
2. buscar al User por el Id
3. Saltear el password prviamente validado

bugs identificados en la v1 del controller:
1. msg no se muestra si intento registrar un usuario que ya existe
2. en login sin usuario no existe mando un 404, 
si las creds estan malas es un 400, esto puede ser un agujero de seguridad
3. si me logeo correctamente se imprime la metadata de la cuenta de usuario
4. getMe siempre va a devolver un 200 pues toma en cuenta la sesion activa 
(que sucede en multisesion?)
5. idem para logout, ambos request estan basados en una hash valido
6. cuando el password se actualiza se vuelve a imprimir la metadata del usuario, 
seguidamente debería hacerse un logout
7. para actualizar y eliminar toma en cuenta la sesion activa, pero si por ejemplo,
mando datos que ya existe lo deja pasar, asi mismo, si secuentro el token de la sesion
puedo borrar el usuario