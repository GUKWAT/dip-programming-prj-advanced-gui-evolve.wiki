### Installation Guide 
## 1. Create a new fork
* Create a copy of this project by forking this repo to your github account.

## 2. Clone the project locally
* Clone your fork by copying its url and clone it in on local machine using the command-line terminal 

```bash
git clone https://github.com/NM-TAFE/dip-programming-prj-advanced-gui-evolve.git
```

## 3. Install Tesseract
Use this link to download the latest Tesseract and install it in your local machine
```bash
https://github.com/UB-Mannheim/tesseract/wiki`
```
## 3. Navigate to the project directory
navigate to the project directory in your terminal

```bash
cd dip-programming-prj-advanced-gui-evolve.git
```

## 4. Create a virtual environment 

Windows 
```bash
python -m venv venv
```

Activate the virtual environment using this command

```bash
.\venv\Scripts\activate
```
Mac OS and Linux
```bash
python3 -m venv./venv # create virtual environment
source venv/bin/activate # activate virtual
```

## 5. Install all Dependencies
```bash
pip install -r requirements.txt
```
## 6. Navigate to the App directory
Click on the app file or

```bash
cd app
```
## 7. Generate a config file by using the following commands
```bash
copy config.example.ini config.ini
```
or CP

```bash
cp config.example.ini config.ini
```

## 8. Run the Application
Run the project on your local machine using the debugger and click the URL link that shows up in your terminal. 
```bash
http://localhost:5000
```

## 9. App Settings Configuration
Open the OcrRoo settings to:
* Create your username
* Add your OpenAi api key
```bash
https://platform.openai.com/account/api-keys
```
* Open the OcrRoo settings and find the path of the tessaract you installed on your local machine
* Choose the path to your preferred IDE where the captured code can be opened in your local IDE


