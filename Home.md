# Welcome to the Nessus-ES wiki!

## This is a high level overview of what you can do with this project.

ExtractFrom-Nessus.ps1 -> Automate-NessusImport.ps1 -> ImportTo-Elasticsearch-Nessus.ps1

1. ExtractFrom-Nessus - Download files from your Nessus Scanner via API Authentication
* Downloads Nessus File
* Moves scan in the Nessus Web UI from the source folder (configurable) to the destination folder (configurable)

Note: The archive feature only works when the ArchiveFolderName (destination folder) is configured, otherwise, scans won't
move in the Nessus Web UI. Not configuring the ArchiveFolderName is ideal for those that run re-occurring scans and are not constantly creating new scans.

2. Automate-NessusImport - Call the ImportTo-Elasticsearch-Nessus script with the variables needed to ingest the .nessus files
* Iterates through all .nessus files in a given directory
* Checks if .nessus file was processed on processedhashes.txt file
* Send unprocessed files to ImportTo-Elasticsearch-Nessus script
* Renames .nessus files to .nessus.processed
* Add file hash of .nessus file to processedhashes.txt file

3. ImportTo-Elasticsearch-Nessus - Ingests files specified to ingest into Elasticsearch.
* Ingests a .nessus file into Elasticsearch

Using all three scripts performs the following:
1. Downloads .nessus files
2. Moves Nessus scans from the source folder to the destination folder in the Nessus Web UI (Only when ArchiveFolderName configured)
3. Ingests .nessus files
4. Adds hash of .nessus file to ensure the scan hasn't been processed
5. Renames .nessus to .processed


To make use of all of the automation scripts:

1. Setup Elasticsearch : Details [here](https://github.com/nicpenning/Nessus-ES/wiki/Quick-Start---Elasticsearch---Kibana)
2. Get Nessus API Keys [Nessus Documentation](https://docs.tenable.com/nessus/Content/GenerateAnAPIKey.htm)
3. Clone this project to the directory of your choosing: `git clone https://github.com/nicpenning/Nessus-ES.git`
4. Provide required details for the Automate-Nessus-Import script inside of the ExtractFrom-Nessus script
5. Run the ExtractFrom-Nessus script supplying required variables
6. Watch the Nessus files get downloaded and then ingested into Elasticsearch - Resolve any issues along the way / Ask questions [here](https://github.com/nicpenning/Nessus-ES/discussions)

To fully automate the ingestion on a daily, weekly, or monthly schedule you could create a scheduled task to have the ExtractFrom-Nessus.ps1 script kick off as needed.