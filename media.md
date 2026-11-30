# caca-utils

- `cacaview <filename>` para ver una imagen en código ascii desde terminal
- `img2txt <filename>` para obtener la representación de una imagen en texto.


# chafa

- `chafa <filename>` para ver una imagen en terminal (esta acción depende del tipo de terminal y si esta soporta mostrar gráficos en ella)


# imagemagick

- `convert -resize n% <filename>.<extension>` para generar una copia redimensionada de una imagen.
- `mogrify -resize n% <filename>.<extension>` para redimensionar una imagen.


# ffmpeg

- `ffmpeg -i image.jpg -vf scale=256:-1 image.ico` para generar un archivo .ico desde cualquier tipo de imagen.
- `ffmpeg -i video.mp4 -i audio.mp3 -c:v copy -c:a <copy/aac> -map 0:v:0 -map 1:a:0 output.mp4` para mezclar un video y un audio.
- `ffmpeg -i inputVideo.mkv -map 0:x -acodec copy -vcodec copy outputVideo.mp4` para extraer el video de un archivo mkv.
- `ffmpeg -i inputVideo.* -vf scale=iw*0.0:ih*0.0 outputVideo.*` para ajustar las dimensiones de un video.
- `ffmpeg -i audio.mp3 -i imagen.jpg -map 0 -map 1 audioImagen.mp3` para agregar una imagen a un audio.
- `ffmpeg -i audio.mp3 -metadata artist='<artist>' outAudio.mp3` para agregar el metadato 'artist' a un archivo de audio.
- `ffmpeg -i audio.mp3 -metadata title='<title>' outAudio.mp3` para agregar el metadato 'title' a un archivo de audio.
- `ffmpeg -i audio.mp3 -metadata album='<album>' outAudio.mp3` para agregar el metadato 'album' a un archivo de audio.
- `ffmpeg -i audio.mp3 -metadata genre='<genre>' outAudio.mp3` para agregar el metadato 'genre' a un archivo de audio.
