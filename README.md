# Exploring RAG Using Harry Potter

### Installing Dependencies
Note: These were all completed on a 2018 Macbook Pro running an Intel chip

1. If these are not installed, run the following:
- `xcode-select --install`
-  `brew install rust`
- `brew install cmake`
- `brew install libmagic poppler tesseract`

2. Create venv in project folder: `python3.11 -m venv .venv`

3. Activate venv: `source .venv/bin/activate`

4. Run `pip install --upgrade pip`

5. Run `pip install onnxruntime==1.17.1`

6. Now you can install the rest of the requirements by running:
`pip install -r requirements.txt`

7. Install markdown requirementst by running:
`pip install "unstructured[md]"`

### Create the Database
1. Create the Chroma DB
`python create_database.py`

### Query the Database
1. Query the Chroma DB
`python query_data.py "What house was Draco Malfoy in?"`
