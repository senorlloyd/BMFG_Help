# StepReady

Paste a build123d Python script (for example, one written by Gemini), run it in the browser, preview the part, and download a STEP (or STL) file to import into Onshape.

- Runs entirely in the browser with Pyodide + OCP.wasm (build123d 0.13). Nothing is uploaded.
- Needs cdn.jsdelivr.net, pypi.org and files.pythonhosted.org reachable. First load ≈ 40–60 s, then cached.
- Catches `export_step()` / `show()` calls; otherwise uses a variable named `result` (or the last part defined).
- Includes a copy-ready Gemini prompt, a short tutorial, and a "copy error for Gemini" fix button.
