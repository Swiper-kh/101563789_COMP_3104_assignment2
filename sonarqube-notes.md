Created a second Azure VM (vm2-sonarqube) and installed Java 21 and PostgreSQL 16.
Created a sonarqube user and database in PostgreSQL, then installed SonarQube 26.10 as a service.
SonarQube runs on port 9000, and I opened the port in Azure with an inbound rule (AllowSonarQubePort).
SonarQube URL: http://130.107.144.241:9000
