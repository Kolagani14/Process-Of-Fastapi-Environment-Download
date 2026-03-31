# Process-Of-Fastapi-Environment-Download
🔴 Correct way to set up FastAPI environment
1. Create virtual environment
-python -m venv venv
2. Activate it
   Windows:
       -venv\Scripts\activate
   Mac/Linux:
       -source venv/bin/activate

- If this step fails, you’re either in the wrong folder or Python isn’t configured properly.

3. Install FastAPI + server
    - pip install fastapi uvicorn
4. Verify installation
    - pip list

You should see:
fastapi
uvicorn

If not → your environment is broken or not activated.

5. Run a basic app

Create main.py:

**from fastapi import FastAPI
app = FastAPI()
@app.get("/")
def home():
    return {"message": "FastAPI working"}**

Run:
uvicorn main:app --reload

Open:
http://127.0.0.1:8000/docs

🧠 Two real mistakes people make
❌ Example 1: Installing globally
pip install fastapi
No virtual env.

👉 Problem:

Breaks other projects
Version conflicts
❌ Example 2: Forgetting activation
You create venv but don’t activate it.

👉 Result:
Packages install in system Python
Your project “randomly breaks”
