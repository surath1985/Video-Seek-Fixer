Serve over HTTP, not file://: 
Module workers and WASM loading usually fail on direct file:// opens. 

Run a quick local server in the file's folder 
(e.g., python -m http.server 8080 and 
open http://localhost:8080/mp4-seek-fixer.html).
