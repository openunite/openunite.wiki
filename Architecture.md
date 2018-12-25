## General
SPA + RESTful API both running on Docker

### Frontend
Main language: Typescript

UI frameworks: React, Blueprint, SASS

### Backend
Main language: Typescript

Framework: Koa

Database: PostgreSQL


## Sync
Data from remote hubs is sync'd to the local DB. Event searches is always over remote copies and not to remote services. 

Data lifecycle: Sync'd data gets cleaned up after X days, own data stays forever