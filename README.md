# Mini-SIEM-Security-Information-and-Event-Management-using-ELK-Stack
2. Objectives

The main objectives of this project are:

Build a Mini SIEM using the ELK Stack (Elasticsearch, Logstash/Filebeat, and Kibana).
Collect system and security logs from a Fedora Linux machine.
Store logs in Elasticsearch for efficient searching and analysis.
Visualize security events through Kibana dashboards.
Simulate basic security incidents (e.g., failed SSH logins) and detect them using collected logs.
Document findings and recommend mitigation strategies.

3. Scope
In Scope
Install and configure Elasticsearch.
Install and configure Kibana.
Install and configure Filebeat.
Collect Linux system logs.
Monitor authentication (SSH) logs.
Create Kibana dashboards.
Simulate security events.
Perform basic incident response.
Generate a final report.
Out of Scope
Monitoring multiple enterprise servers.
Cloud-based SIEM integration.
Malware development.
Real-world attacks on public systems.
Commercial SIEM products (Splunk, QRadar).

5. Tools Required
Tool	Purpose
Fedora Linux	Operating System
Elasticsearch	Store and index logs
Kibana	Dashboard and visualization
Filebeat	Log collection
Terminal	Command execution
Firefox Browser	Access Kibana
Git & GitHub	Version control
LibreOffice Writer	Report writing
OBS Studio	Screen recording

7. Timeline
Week	Activities
Week 1	Install Elasticsearch, Kibana, Filebeat
Week 2	Configure Filebeat and collect logs
Week 3	Create Kibana dashboards
Week 4	Simulate incidents (failed SSH logins)
Week 5	Analyze logs and perform incident response
Week 6	Prepare report, GitHub repository, and presentation video

9. Network Diagram
                     +----------------------+
                     |   Fedora Linux VM    |
                     |  (Log Source)        |
                     +----------+-----------+
   
                                |
                                | System Logs
                                |
   
                         +------+------+
                         |   Filebeat   |
                         +------+------+
                                |
                                | Sends Logs
                                |
   
                    +-----------v-----------+
                    |   Elasticsearch       |
                    |  Log Storage & Search |
                    +-----------+-----------+
                                |
                                | Data Query
                                |
   
                    +-----------v-----------+
                    |       Kibana          |
                    | Dashboards & Analysis |
                    +-----------+-----------+
                                |
                                |
   
                             User/Analyst
