[Course overview](../)

# Streaming Spotify events

Enrich simulated listening events with song metadata and persist the results in Cassandra.

[Report](Report/Report.pdf) | [Notebook](Report/Report.ipynb) | [CQL results](Cassandra/CQL%20query%20results.txt) | [Sample rows](Cassandra/Cassandra%20persisted%20lines%20sample.txt)

## Pipeline

```mermaid
flowchart LR
    A[Python producer] --> B[Kafka]
    B --> C[Spark Structured Streaming]
    D[Song metadata] --> C
    C --> E[Cassandra]
```

The [producer](Scripts/producer.py) publishes to `spotify_songs`. The [Spark job](Scripts/spark_stream_to_cassandra.py) reads new messages and processes batches on a 30-second trigger.

Before running locally, align both scripts with the [metadata CSV](data/spotify-songs.csv). The Spark script expects `/vagrant/spotify-songs.csv` and Kafka at `localhost:29092`. Configure Cassandra and the Spark connectors, then start the consumer before generating events because the stream starts at the latest offsets.

## Cassandra data model

The Cassandra table was designed to store listening history by person and hour.

The table supports queries such as:
- Songs listened to by a person during a specific hour
- Average danceability for a person during a specific hour

The partition key is based on `person_name` and `listen_hour`, while `listened_at` and `song_name` are used for ordering and uniqueness.

## Querying Cassandra
The assignment included CQL queries to check the stored data.

Example queries included:
- Calculating average danceability for a specific person and hour
- Listing songs listened to by a person during a specific hour
