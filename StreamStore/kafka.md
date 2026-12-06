# Install Pycharm
# Create Project StreamStore

# Create Docker Compose file: 
Right-click .venv > New > File
Name: docker-compose.yaml

# Create python file: 
filename: new_order.py

# Install confluent-kafka library
# Terminal: 
pip3 install confluent-kafka

# Terminal: 
# kafka-topics : create, delete a topic or retrieve a list of topics associated with a Kafka cluster
docker exec -it kafka kafka-topics --bootstrap-server localhost:9092 --list 

# --describe : list the configuration properties and values for the topic
docker exec -it kafka kafka-topics --bootstrap-server localhost:9092 --describe --topic orders

# --kafka-console-consumer : to consume records from a topic

