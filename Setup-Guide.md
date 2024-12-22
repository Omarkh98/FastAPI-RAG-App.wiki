## 1 - Knowledge Base
First, to download our chunked jsonl knowledge base goto [Knowledge Base](https://drive.google.com/file/d/1_4BNVhkEaAOngTAsgLgh38kWe0aQdrqW/view?usp=drive_link) 

## 2- Installing Requirements and Modules
```bash
pip install -r requirements.txt
```

## 3- FAISS Indices - Models
### [Light Index](https://drive.google.com/file/d/1qOECFQ_Df_sBCextiqRbPjeKHTFXpbdW/view?usp=sharing) (384 dims, all-MiniLM-L6-v2)
### [Normal Index](https://drive.google.com/file/d/1-0ncb5rZ-9SSosAocHnuR6iYIfLLdtNE/view?usp=sharing) (768 dims, all-mpnet-base-v2)

Update `VECTORSTORE_PATH` in `rag/vanilla_RAG.py` and `server/fastapi_router.py` and run your model.

## 4- Connecting to FAU endpoints - CISCO VPN
### Step 1: Install CISCO AnyConnect Client
Connect to ```vpn.fau.de```

### Step 2: Login using ```Idm``` username and password


## 5- Running the server
Run
```bash
uvicorn main:app --host 0.0.0.0 --port 8080
```
Change port as necessary

To quit the application run ```^c``` on mac

## 6- Running a Query
Run
```bash
curl -X POST "http://127.0.0.1:8080/api/query" \
-H "Content-Type: application/json" \
-d '{"query": "What are the prerequisites for the Data Science course?"}
```
Change query content as preferred

Make sure port number matches

## 7- Running The Server Using Docker
### Step 1: Open Docker application on your local machine

### Step 2: From your CMD in the project directory

For **first time** build run `docker-compose up --scale fastapi-server=3` - creates 3 instances of the server

For **existing build** run `docker-compose up` or `docker-compose up --build`

## 8- Server Health Tracking System [Prometheus + Grafana]
### Step 1: Run APP using Docker

### Step 2 [Prometheus]: 
Run Prometheus script:
```bash
./prometheus --config.file=src/project/prometheus.yml
```
Open browser:

Goto ```localhost:9090```

Goto `Targets` -> `Health Tracking`

### Step 3 [Grafana]: 
Run Grafana script:
```bash
brew install grafana
```
Start Grafana services:
```bash
brew services start grafana
```
Open browser:

Goto ```localhost:3000```

Goto `Dashboards`