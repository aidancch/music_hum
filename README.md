# Music Hum Study Apps

## Local server
```
cd music_hum/
python3 -m http.server 8000
```

Then open:
- Midterm listening: http://localhost:8000/
- Midterm readings: http://localhost:8000/readings.html
- Final listening: http://localhost:8000/final_listening.html
- Final readings: http://localhost:8000/final_readings.html

After editing `.txt` reading files, refresh the page (with the server running) so `fetch` picks up changes.
