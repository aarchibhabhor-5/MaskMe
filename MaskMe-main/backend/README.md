# Backend documentation
   # Technical Architecture

   # Requirements for installation:
     1.Create a file of exact same name in the MaskMe-main folder but with extension .env (MaskMe.env).
     2. Open that file with notepad and write the following code in it-
        API_BASE_URL=http://127.0.0.1:8000
        VITE_API_BASE_URL=http://127.0.0.1:8000

   # Setup and Installation
     1. Open comand prompt and locate your folder in it using the cd command.
     2. Open backend (cd backend).
     3. Type venv\Scripts\activate , this command is used to activate an isolated Python virtual environment on Windows.
     4. pip install -r requirements.txt 
     5. pyhton -m uvicorn app.main:app --reload
        

