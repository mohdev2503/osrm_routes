# OSRM Routing Service with Docker Compose

This project uses Docker Compose to set up a full OSRM routing service for Iran. It automates the entire process, from data extraction to running the final routing engine, ensuring a seamless and reproducible setup. The setup is designed for car profiles and uses the Multi-Level Dijkstra (MLD) algorithm for fast route calculations.

## Prerequisites

Before you begin, ensure you have the following installed on your system:

- **Docker**: The platform that runs the containers
- **Docker Compose**: The tool to define and run multi-container Docker applications

## Setup and Usage

Follow these steps to get the OSRM service up and running:

### 1. Download the OSRM Data

You need to download the OpenStreetMap (OSM) data file for Iran. Place this file in a new directory named `data` in the same location as your `docker-compose.yml` file.

```bash
mkdir data
cd data
wget https://download.geofabrik.de/asia/iran-latest.osm.pbf
```

### 2. Create an Environment File

The `osrm-car-routed` service uses an environment file (`.env`) to configure the port. Create a file named `.env` in the same directory as your `docker-compose.yml` file and add the following line:

```ini
port_osrm=5000
```

You can change `5000` to any port you prefer, just make sure it's available on your machine.

### 3. Run the Docker Compose Services

With your data file and `.env` file in place, you can now start the services. The `docker-compose.yml` is configured to run each step of the OSRM data processing pipeline in sequence, thanks to `depends_on` and `condition: service_completed_successfully`.

This command will build and run all the necessary containers:

```bash
docker-compose up
```

The initial process will take some time, as it needs to perform several steps:

1. **osrm-car-extract**: Extracts road network data from the `.osm.pbf` file
2. **osrm-car-contract**: Simplifies the road network for faster queries
3. **osrm-car-partition**: Partitions the graph for the MLD algorithm
4. **osrm-car-customize**: Customizes the partitioned graph
5. **osrm-car-routed**: Starts the OSRM routing server

### 4. Access the OSRM Service

Once the `osrm-car-routed` container is running and stable, the OSRM service will be available. You can now send routing requests.

**Health Check**: You can check if the server is responsive by visiting the following URL in your web browser:

```
http://localhost:5000/
```

**Example Routing Request**: To get a route between two points, you can use a URL similar to this (replace the coordinates with your desired start and end points):

```
http://localhost:5000/route/v1/car/-0.13,51.52;-0.2,51.5
```

## Understanding the Docker Compose File

The `docker-compose.yml` file orchestrates a series of services, each performing a specific step in the OSRM workflow.

### Key Components

- **Services** (`osrm-car-extract`, `osrm-car-contract`, etc.): Each service represents a container that runs a specific OSRM command
- **container_name**: Provides a custom, human-readable name for each container
- **image**: Specifies the official `osrm/osrm-backend` Docker image used for all services
- **volumes**: Mounts the local `./data` directory into the container's `/data` directory, allowing all services to access the same input and output files
- **entrypoint**: Overrides the default command in the Docker image to run a specific OSRM tool (e.g., `osrm-extract`, `osrm-contract`)
- **depends_on**: Ensures that services run in a specific order. For example, `osrm-car-contract` will not start until `osrm-car-extract` has successfully completed
- **command**: Specifies the command to run when the `osrm-car-routed` container starts, including the routing algorithm (`mld`) and the maximum table size
- **networks**: All services are connected to a single `osrm-network`, which allows them to communicate with each other if needed (though not strictly required for this sequential setup)

## Example Docker Compose File

Here's an example of what your `docker-compose.yml` file might look like:

```yaml
version: '3.8'

services:
  osrm-car-extract:
    container_name: osrm-car-extract
    image: osrm/osrm-backend
    volumes:
      - ./data:/data
    entrypoint:
      - osrm-extract
    command:
      - -p
      - /opt/car.lua
      - /data/iran-latest.osm.pbf
    networks:
      - osrm-network

  osrm-car-contract:
    container_name: osrm-car-contract
    image: osrm/osrm-backend
    volumes:
      - ./data:/data
    entrypoint:
      - osrm-contract
    command:
      - /data/iran-latest.osrm
    depends_on:
      osrm-car-extract:
        condition: service_completed_successfully
    networks:
      - osrm-network

  osrm-car-partition:
    container_name: osrm-car-partition
    image: osrm/osrm-backend
    volumes:
      - ./data:/data
    entrypoint:
      - osrm-partition
    command:
      - /data/iran-latest.osrm
    depends_on:
      osrm-car-contract:
        condition: service_completed_successfully
    networks:
      - osrm-network

  osrm-car-customize:
    container_name: osrm-car-customize
    image: osrm/osrm-backend
    volumes:
      - ./data:/data
    entrypoint:
      - osrm-customize
    command:
      - /data/iran-latest.osrm
    depends_on:
      osrm-car-partition:
        condition: service_completed_successfully
    networks:
      - osrm-network

  osrm-car-routed:
    container_name: osrm-car-routed
    image: osrm/osrm-backend
    volumes:
      - ./data:/data
    ports:
      - "${port_osrm}:5000"
    command:
      - --algorithm
      - mld
      - /data/iran-latest.osrm
    depends_on:
      osrm-car-customize:
        condition: service_completed_successfully
    networks:
      - osrm-network

networks:
  osrm-network:
    driver: bridge
```

## Troubleshooting

- If you encounter port conflicts, change the `port_osrm` value in your `.env` file
- The initial processing of large OSM files (like Iran) can take considerable time and memory
- Ensure your Docker installation has access to sufficient resources (CPU, RAM) for optimal performance
