# Joseph Story Portfolio

The personal website and digital CV for [joseph-story.com](https://joseph-story.com). Page content lives in [templates](./templates), and images are in [static/assets/images](./static/assets/images).

## Run locally on Windows with Conda

1. Open **Anaconda Prompt** from the Start menu and use `cd /d "C:\path\to\portfolio"` to go to the repository folder (the one containing [server.py](./server.py)). Replace the example path with your checkout's path.
2. Create and activate a Conda environment, then install the dependencies from [requirements.txt](./requirements.txt). The environment uses Python 3.10 for compatibility with the pinned dependencies, regardless of the Python version in your base environment.

   ```bat
   conda create --name portfolio python=3.10 pip
   conda activate portfolio
   python -m pip install -r requirements.txt
   ```

3. Start the Flask development server:

   ```bat
   set "FLASK_APP=server.py"
   python -m flask run --host 127.0.0.1 --port 5000
   ```

4. Open [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser. Press `Ctrl+C` in Anaconda Prompt to stop the server. If port `5000` is already in use, change it to `5001` in both the command and the browser URL.

On later visits, open Anaconda Prompt in the repository folder, run `conda activate portfolio`, and start the server as shown above.
