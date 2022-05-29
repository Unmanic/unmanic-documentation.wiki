for f in *.avi; do
        ffmpeg  -c:v hevc -i "$f" -map 0 -c copy  -y "${f%.*}.mp4"
done