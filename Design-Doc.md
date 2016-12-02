# Design Doc for Online Judge
## Background
The previous [Online Judge for NJUPT](http://acm.njupt.edu.cn) was developed about 6 years ago. It was written in Java and deployed on Windows. Its code is hard to read and lacks of documentation. The only thing we can do is to reboot the server when it went down occasionally. So we are planning to develop a new generation online judge system with new technology stack support.

## Objective
* Classic OJ functions like Local Judge, Virtual Judge, DIY Contest, Formal Contest.
* Modularization. Designed for distributed deployment.
* Fast deployment and convenient extending of judging node.
* Separation of frontend and backend. Backend only provides RESTful APIs.

## General
* The whole project consists of two major parts - **Frontend** and **Backend**. And Backend are formed by four modules - **Web backend**, **Database**, **Judging node** and **Daemon**.
* **Frontend** focused on the interaction logic with users and display/submit data based on the APIs provided by the backend.
* **Web Backend** provides RESTful APIs for frontend, like retrieving description of problems, list of problems and contests, information of contest, and also submitting code etc. To achieve better performance and user experience, we need to reduce time-consuming work in this module. So we use async RPC to call Daemon to execute some time-consuming tasks, e.g. call Daemon to add one submit record into message queue to start judging/rejudging process.
* **Database** consists an RDBMS(e.g. MySQL), an in-memory NoSQL(e.g. Redis) and a message queue broker(e.g. RabbitMQ).
* **Judging node** has two types - local judge and virtual judge. It retrieves submitted code from message queue, comparing output to testing data by executing the code or using crawler to submit it to other OJs to get results. Then it uses RPC to call service in Daemon to update the submission status in Database. In local judge, we need a judging core module here to start a sandbox environment to run the code safely. Judging node can be extended by starting more instants.
* **Daemon** is a daemon service combination running in the background, including some RPC serivces. it contains various services like monitoring status of the system, updating status of submission by receiving RPC call from Judging node and executing judging/rejudging commands by receiving RPC call from Web Backend etc.
* Each module is running in separated Docker containers for convenience of deployment and modularization.

Here is the flow chart

[[images/noj_flow_chart.png]]

## Technology Stack

### Frontend
Programming Language:
* HTML (Markup language)
* CSS (Style sheet language)
* Javascript (logic side for frontend)

Application
* webpack (module bundler)

Libraries:
* vue (a progressive framework for building user interfaces)

### Backend
Programming Language:
* Go (Backend develop, Test)
* Python (Test, Deployment)
* C/C++ (Judging node core)

Application:
* RabbitMQ (Message Queue)
* MariaDB (RDBMS)
* Redis (NoSQL, In-memory DB, cache)
* Docker (Container)
* Nginx (Web Server)

Libraries:
* gPRC (An RPC library and framework)
* protobuf (Google's data interchange format)

## Details
* [Frontend Design](Frontend Design)
* [Backend Design](Backend Design)
