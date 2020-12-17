# Overview - Welcome to the Nessus-ES wiki!

## This is a high level overview of what you can do with this project.

1. ExtractFrom-Nessus - Download files from your Nessus Scanner via API Authentication

2. Automate-NessusImport - Call the ImportTo-Elasticsearch-Nessus script with the variables needed to ingest the .nessus files

3. ImportTo-Elasticsearch-Nessus - Ingests files specified to ingest into Elasticsearch.


To make use of all of the automation scripts:

1. Get Nessus API Keys [Nessus Documentation](https://docs.tenable.com/nessus/Content/GenerateAnAPIKey.htm)
2. Clone this project to the directory of your choosing: `git clone https://github.com/nicpenning/Nessus-ES.git`
3. Uncomment the last two commented lines in the Automate-Nessus-Import script
4. Provide required details for the Automate-Nessus-Import script inside of the ExtractFrom-Nessus script
5. Run the ExtractFrom-Nessus script supplying required variables
6. Watch the Nessus files get downloaded and then ingested into Elasticsearch - Resolve any issues along the way / Ask questions [here](https://github.com/nicpenning/Nessus-ES/discussions)