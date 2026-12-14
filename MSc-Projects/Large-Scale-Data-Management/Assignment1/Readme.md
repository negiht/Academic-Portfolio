[Course overview](../)

# Batch processing with Hadoop

Count words in Dracula and compare Spotify danceability by country and month.

[Read the report](Large_Scale_Data_Management_Assignment_1_Report.pdf) | [Word counts](MapReduceOutputs/DraculaWordCountOutput.txt) | [Spotify results](MapReduceOutputs/SpotifyPart2Output.txt)

## Reading the output

For the AE group in October 2023, the highest danceability score was 0.927 against a group average of 0.657. The [aggregation code](SpotifyMapReduce/SpotifyDanceability.java) carries a sum and count as well as a maximum and song name. This allows partial groups of different sizes to merge without averaging their averages.

See the [job driver](SpotifyMapReduce/DriverSpotify.java) for Hadoop configuration. The [novel](SrcFiles/Dracula.txt) is included. The Spotify batch input needs to be supplied separately.

## Word count

The first part used the text of the Gothic horror novel *Dracula* as input data.

The process included:
- Downloading the text file from Project Gutenberg
- Copying the file into the Hadoop namenode Docker container
- Uploading the file into HDFS
- Modifying the Java driver to use the Dracula text file
- Rebuilding the project using Maven
- Running the WordCount MapReduce job
- Saving the execution log and output results

## Part 2: Spotify Danceability Analysis
The second part used a Spotify dataset and a custom MapReduce job.

For each `country:YYYY-MM` key, the program calculated:
- The most danceable song
- The maximum danceability value
- The average danceability value

The Java implementation included:
- A Mapper to parse CSV rows and emit country-month keys
- A CSV-safe split to handle commas inside quoted values
- A custom Writable for partial aggregation
- A Combiner to reduce intermediate data
- A Reducer to calculate the final maximum and average danceability
