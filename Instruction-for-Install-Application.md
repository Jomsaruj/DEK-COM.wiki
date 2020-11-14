### Note that please upgrade your pip to be the latest version and install virtualenv in your machine!

upgrade your pip with this command

window
```
	python -m pip install --upgrade pip
	python -m pip --version
	# Check consistency. This should be the same thing.
	pip --version
```

MacOs/ Linux
```
	python3 -m pip install --upgrade pip3
	python3 -m pip --version
	# Check consistency. This should be the same thing.
	pip3 --version
```

install virtualenv

On Linux/MacOS the commands are usually python3 and pip3; on other systems just python and pip

```
	python -m pip install virtualenv
```

Prerequisites

- Python 3.8.3 
- Django 3.1

#### Installation Steps

1. Clone DEK-COM project to your local machine

Open the terminal and follow the command below

```
	git clone https://github.com/Jomsaruj/DEK-COM.git
```
2. Go to the directory that you clone the project
```
   cd DEK-COM
```

3. Generate new virtual enviroment.
   (window)
```
	virtualenv env
```
(MacOs/Linux)

```
	virtualenv venv
```

4. Activate virtualenc

	go to env directory and then activate it

windows
```
	cd env
	Scripts\activate
```
after you did this section you should see (env) in your terminal

```
	(env) C:\wine\DEK-COM\env>
```
for MacOs and Linux

```
	source venv/bin/activate
```
5. Go out from the env directory

```
	(env) C:\wine\DEK-COM\env>cd..
	
	#we should see terminal like below

 	(env) C:\wine\DEK-COM>
```
6. Install requirements for apllication

```
	pip install -r requiremets.txt
```

7. Migrate the application

```
	python manage.py migrate
```

8. Run the server

```
	python manage.py runserver
```

9. Go to http://127.0.0.1:8000/

10. try to create account and login to the DEK-COM page

11. After you finish type command  ```deactivate``` to exit the virtualenv