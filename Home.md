Setting up mlflow (via GCP)

Step 0 : SET GOOGLE_APPLICATION_CREDENTIALS
* Storage Object Admin
* Cloud SQL Editor
* export GOOGLE_APPLICATION_CREDENTIALS= path_to_service_account

Step 1 : Create SQL instance
* Create and run a postgresql instance in GCP.
* Create a database and a user in the sql instance

Step 2 : Setup connection to SQL instance
* Dowload cloud_sql_proxy : curl -o cloud_sql_proxy https://dl.google.com/cloudsql/cloud_sql_proxy.darwin.amd64
* Make the proxy executable : chmod +x cloud_sql_proxy
* Start the proxy : ./cloud_sql_proxy -instances=[PROJECT_ID]:[Zone]:[InstanceName]=tcp:5432 -credential_file=$GOOGLE_APPLICATION_CREDENTIALS
* For example : ./cloud_sql_proxy -instances=prev-boulpat-dev:europe-west1:mlflowsqlinstance=tcp:5432 -credential_file=$GOOGLE_APPLICATION_CREDENTIALS

step 3 : Install postgresql
* brew install postgresql pip install psycopg2

step 4 : Install Mlflow
* pip install Mlflow

step 5 : Run mlflow server
* In a new terminal , start the MLflow server with a command:
* mlflow server --backend-store-uri ://:@:/`. `
* Example : mlflow server --backend-store-uri postgresql://postgres:********@127.0.0.1:5432/postgres --default-artifact-root gs://mlflow_warehouse

Run the Basic mlflow.py file and use the GUI




Code in Terminal
$GOOGLE_APPLICATION_CREDENTIALS
export GOOGLE_APPLICATION_CREDETENTIALS=/Users/matin-s_mac/Documents/Professional/Sirius/Data Science/Learning/Demand_forecasting/demopurpose-314309-fce38718c3fe.json
