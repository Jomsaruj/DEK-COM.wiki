## Prerequisites(required)

| Name   | Required version(s) |
|----------|:-------------:|
| Python |  3.7 or higher | 
| Django |  3.1 or higher  |  

## Upgrade your Python `pip` to be the latest version 

On Linux/MacOS the commands are usually `python3` and `pip3`; on other systems just `python` and `pip`.

* #### Windows
```
	python -m pip install --upgrade pip
	python -m pip --version
	# Check consistency. This should be the same thing.
	pip --version
```

* #### Linux/MacOS
```
	python3 -m pip install --upgrade pip
	python3 -m pip --version
	# Check consistency. This should be the same thing.
	pip3 --version
```

## Install virtualenv

You can run Python apps in a virtual environment that contains a separate, stand-alone copy of Python and all the Python add-ons that the application requires. You can read more information at [How to use virtualenv](https://cpske.github.io/ISP/django/virtualenv)

* #### Windows

```
	python -m pip install virtualenv
```

* #### Linux/MacOS

```
	python3 -m pip install virtualenv
```

## Installation Steps

### 1. Clone DEK-COM repository to your local machine

   Open the terminal and follow the command below

```
	git clone https://github.com/Jomsaruj/DEK-COM.git
```
### 2. Navigate to the project directory
```
        cd DEK-COM
```

### 3. Generate new virtual environment
   * #### Windows
```
	virtualenv env
```
* #### MacOs/Linux

```
	virtualenv venv
```

### 4. Activate virtualenv

* #### Windows
```
	cd env
	Scripts\activate
        cd..
```
* #### Linux/MacOS

```
	source venv/bin/activate
```
### 5. Required software installation

```
	pip install -r requirements.txt
```

### 6. Running migrations
* #### Windows
```
	python manage.py migrate
```
* #### Linux/MacOS
```
	python3 manage.py migrate
```

### 7. Run the server
* #### Windows

```
	python manage.py runserver
```
* #### Linux/MacOS

```
	python3 manage.py runserver
```
### 8. Go to http://127.0.0.1:8000/

### 9. Try to create account and login to the DEK-COM page

### 10. Deactivate 

```
	deactivate
```
