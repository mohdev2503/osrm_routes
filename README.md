OSRM Routing Service with Docker Compose
This project uses Docker Compose to set up a full OSRM routing service for Iran. It automates the entire process, from data extraction to running the final routing engine, ensuring a seamless and reproducible setup. The setup is designed for car profiles and uses the Multi-Level Dijkstra (MLD) algorithm for fast route calculations.

Prerequisites
Before you begin, ensure you have the following installed on your system:

Docker: The platform that runs the containers.

Docker Compose: The tool to define and run multi-container Docker applications.

Setup and Usage
Follow these steps to get the OSRM service up and running:

Download the OSRM Data: You need to download the OpenStreetMap (OSM) data file for Iran. Place this file in a new directory named data in the same location as your docker-compose.yml file.

Bash

mkdir data
cd data
wget https://download.geofabrik.de/asia/iran-latest.osm.pbf
Create an Environment File: The osrm-car-routed service uses an environment file (.env) to configure the port. Create a file named .env in the same directory as your docker-compose.yml file and add the following line:

Ini, TOML

port_osrm=5000
You can change 5000 to any port you prefer, just make sure it's available on your machine.

Run the Docker Compose Services: With your data file and .env file in place, you can now start the services. The docker-compose.yml is configured to run each step of the OSRM data processing pipeline in sequence, thanks to depends_on and condition: service_completed_successfully.

This command will build and run all the necessary containers:

Bash

docker-compose up
The initial process will take some time, as it needs to perform several steps:

osrm-car-extract: Extracts road network data from the .osm.pbf file.

osrm-car-contract: Simplifies the road network for faster queries.

osrm-car-partition: Partitions the graph for the MLD algorithm.

osrm-car-customize: Customizes the partitioned graph.

osrm-car-routed: Starts the OSRM routing server.

Access the OSRM Service: Once the osrm-car-routed container is running and stable, the OSRM service will be available. You can now send routing requests.

Health Check: You can check if the server is responsive by visiting the following URL in your web browser:

http://localhost:5000/
Example Routing Request: To get a route between two points, you can use a URL similar to this (replace the coordinates with your desired start and end points):

http://localhost:5000/route/v1/car/-0.13,51.52;-0.2,51.5
Understanding the Docker Compose File
The docker-compose.yml file orchestrates a series of services, each performing a specific step in the OSRM workflow.

Services (osrm-car-extract, osrm-car-contract, etc.): Each service represents a container that runs a specific OSRM command.

container_name: Provides a custom, human-readable name for each container.

image: Specifies the official osrm/osrm-backend Docker image used for all services.

volumes: Mounts the local ./data directory into the container's /data directory, allowing all services to access the same input and output files.

entrypoint: Overrides the default command in the Docker image to run a specific OSRM tool (e.g., osrm-extract, osrm-contract).

depends_on: Ensures that services run in a specific order. For example, osrm-car-contract will not start until osrm-car-extract has successfully completed.

command: Specifies the command to run when the osrm-car-routed container starts, including the routing algorithm (mld) and the maximum table size.

networks: All services are connected to a single osrm-network, which allows them to communicate with each other if needed (though not strictly required for this sequential setup).
