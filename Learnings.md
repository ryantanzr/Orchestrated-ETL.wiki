# Apache Airflow
* An orchestration tool that helps automate workflows. Structured as a DAG, it guarantees that the program flow starts and finishes
* As of version 2.0, airflow features the Taskflow API, greatly simplifying the learning curve of airflow as we can just use annotations like @Dag and @Task for modelling our task flow, and removing the need of explicitly using XCom (though it is probably useful to learn it regardless).

## Use case
_Given the rising need to analyze data in the industry, one must adapt his arsenal to stay relevant. So I would imagine people ask me, why did you use airflow or when should you use airflow?_

* When realtime data is concerned, airflow can immediately come into play as an orchestrator of ETL pipelines. ( For AI/analytics contexts)
* When other apache products are being considered like beam, kafka and spark. This should allow for seamless integration for a big data project.

***

## Implementation & reflections
_This project utilised postgres, docker (for installation), and pandas as well. The context is to webscrape from amazon on data engineering books. The setup of infrastructure is made easy thanks to docker and the TaskFlow API, what was hard was figuring out how to locate the correct elements with Beautifulsoup._

* The DAG comprises of 1 independent node creating the SQL schema and a subgraph comprising of the ETL pipeline itself (with 1 task group for organisation).
* The ETL pipeline features the usual 3 types of data: raw from the extraction stage, standardisation from the standardisation stage, and lastly the enriched data from enrichment with the enriched and standardised data being stored in the database.

![Screenshot 2025-01-11 at 3 58 14 PM](https://github.com/user-attachments/assets/1f96d495-5409-4f18-bd93-01815026b183)


 


