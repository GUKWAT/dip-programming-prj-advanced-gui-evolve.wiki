### Installation Guide 
## 1. Create a new fork
* Create a copy of this project by forking this repo to your github account.

## 2. Clone the project locally
* Clone your fork by copying its url and clone it in on local machine using the command-line terminal 

* `https://github.com/NM-TAFE/dip-programming-prj-advanced-gui-evolve.git`

## 3. Install Tesseract
Use this link to download the latest Tesseract and install it in your local machine
`https://github.com/UB-Mannheim/tesseract/wiki`

## 3. Navigate to the project directory
navigate to the project directory in your terminal
* `cd dip-programming-prj-advanced-gui-evolve.git` 
## 4. Create a virtual environment 
`python -m venv venv
`
Activate the virtual environment using this command
`.\venv\Scripts\activate
`

## 5. Install all Dependencies
`pip install requirements.txt file
`
## 6. Navigate to the App directory
Go to your app directory

`cd app`

## 8. Run the Application
Run the project on your local machine

`debug app --run`

## 9. App Settings Configuration
Configuration Variables
To use the project, add the following configuration variables to your config.ini file:

openai_api_key: API key for OpenAI
tesseract_executable: Path to Tesseract OCR executable
ide_executable: Path to preferred IDE executable
