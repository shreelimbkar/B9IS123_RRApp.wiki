Welcome to the B9IS123_RRApp wiki!

Windows CMD : 
   Steps for Python setup and Flask Installation
   1. install python from  https://www.python.org/downloads/
       * Python 3 comes with a virtual environment module called venv preinstalled
       * run this command (if # Python 3.3+) $ python -m venv myProject
       * myProject will be created with venv files
       * Now get inside myProject go to \Scripts>activate
       * now you will inside (myProject) mode it will look like this for me [(myproject) C:\Users\Admin\Desktop\test\myproject\Scripts>]
       * now install flask inside Scripts dir pip install Flask 
       * Open Editor create file app.py
          * enter following code :
 
             `from flask import Flask`
             `app = Flask(__name__)`
             `@app.route('/')`
             `def hello_world():`
             `return 'Hello world!'`

       * Now register app.py to flask using this command  **setx FLASK_APP "app.py"**
       * Finally run flask :- **flask run**
       * `Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)`

      