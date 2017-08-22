## Setting up OQS

OQS is designed to require minimal configuration before it can be used, and has a set of defaults that are based on the defaults supplied with the Query Store feature in SQL Server 2016.

After installation OQS is in a dormant state and will not collect any data until you configure and activate it. The Service Broker queue or the SQL Agent will run, but data collection is activated or deactivated via settings in the table `oqs.collection_metadata`.

### Configuration Table

The configuration information for OQS is stored in a single table: 

` CREATE TABLE [oqs].[collection_metadata]`

     (
         [command]             nvarchar (2000),         
         [collection_interval] bigint         NOT NULL, 
         [oqs_mode]            nvarchar (20)  NOT NULL, 
         [oqs_classic_db]      nvarchar (128) NOT NULL, 
         CONSTRAINT [chk_oqs_mode] CHECK ( [oqs_mode] IN ( N'classic', N'centralized' )),
         [collection_active]   bit            NOT NULL
     );

The "command" column stores the data collection stored procedure call. OQS will call this data collection stored procedure in regular intervals to gather query run-time statistics and store them in the OQS.

The "collection_interval" column stores the collection interval in seconds. OQS will use this to control the collection interval for Service Broker scheduling purposes. This is *not* used by the SQL Agent.

The "oqs_mode" column informs OQS which mode is running.

The "oqs_classic_db" column stores the database where OQS is installed and also directs classic mode to only run in that database. SQL Agent scheduling ignores this column.

The "collection_active" column allows OQS data collection to be activated and deactivated. The installation process sets this to 0 (deactivated) and needs changing to allow data collection to occur. _**This column dictates whether OQS performs data collection or not. It is the linchpin of both Service Broker and SQL Agent scheduling.**_

> OQS is designed to read this configuration table for each iteration of the collection loop, meaning the configuration can be reconfigured at any time and be used immediately, without server restarts etc.
