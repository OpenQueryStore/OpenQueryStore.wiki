## Installing OQS

If you experience any issue while trying to install OQS please let us know by raising an issue here on GitHub.

## Minimum requirements

* Latest patched version of Windows Server 2008 or newer
* Latest patched version of .Net Framework (3.5 SP1 or newer)
* SQL Server 2008 or newer (any edition)
* SQL Server Management Studio 2016 or newer (For Custom Reports)
* Patience and understanding for a pre v 1.0 project
* Systems using [FIPS-140-2 compliance](https://support.microsoft.com/en-us/help/955720/instructions-for-using-sql-server-2008-in-fips-140-2-compliant-mode) are **not** supported

## Pre-Installation

Before installing OQS, a decision must be made about the collection mode that should be usesd. OQS offers two different data collection modes: "Classic" and "Centralized"

### Classic (Available from first version)

Classic mode acts very similarly to the Query Store feature inside SQL Server 2016 and onward. OQS is activated at the database level i.e. you choose which database should have OQS installed into it. The OQS setup then creates a schema (oqs) and creates the OQS objects to enable data capture and storage. Query runtime statistics are collected for the queries run inside the database where OQS has been installed. Classic mode uses Service Broker to control the data collection and cleansing processes and requires the creation of authentication certificates. 

>The uses of certificates is both a requirement of OQS in classic mode and a security aspect to allow data collection with a minimized permission set.

### Centralized (Planned for a future release, NOT currently available)

Centralized mode is ideal for users who wish to have OQS collect query statistics for multiple databases inside one instance, and store the statistics in a central database. This mode offers more flexibility in the collection method and provides a mode which avoids requiring to create new objects inside an existing database (possibly a problem for 3rd party application databases).

The collection methods for centralized mode are: Service Broker for lightweight / minimal administration or SQL Agent (where available) for more active administration / control.

## Installation of OQS
Installing OQS is a simple process. 

### Automated

1. If you have access to the internet you can just run the following line on a PowerShell console and it will download the most recent and stable version and put it on your Documents folder
```powershell
Invoke-Expression (Invoke-WebRequest -UseBasicParsing https://raw.githubusercontent.com/OpenQueryStore/OpenQueryStore/master/Download.ps1)
```

2. On the same window paste the following line, change the values of `<Instance>`, `<dbName>` and `<path>` and we  will install it for you.
```powershell
.\Install.ps1 -SqlInstance <Instance> -Database <dbName> -InstallationType Classic -CertificateBackupPath "<path>"
```

Note: If you do not have internet access you can copy all the files from other computer and then, on a PowerShell session navigate to your folder and just run the 2nd line of code.

### Manual

1. Open the appropriate installer (classic or centralized) in your favorite T-SQL editor.
2. Connect to the SQL Server instance where you wish to install OQS.
3. Launch a new query window and make sure the correct user database in which you want to install OQS is selected.
4. Run the entire T-SQL code in the Install*.sql file **_For the classic mode installation, also follow instructions in the InstallOQSServiceBrokerCertificate.sql file_**
5. You're done!

OQS is now installed on your system, but will not actually start to collect data until you are ready. The next step is to ensure the settings are as you desire and then begin data collection.

Head over to the ["Setup" page](https://github.com/OpenQueryStore/OpenQueryStore/wiki/Setup) for more details on the next steps.

## Importing the OQS Dashboard

The OQS Dashboard can be viewed directly from SSMS (2016 or 2017).

1. Download the OQS Dashboard .rdl file from the GitHub page and store it on a machine with SSMS installed.
2. Rightclick on a user database that has the OQS enabled and select "Reports - Custom Reports".
3. Navigate to the location were you stored the OQS Dashboard .rdl and open it.
4. The OQS Dashboard should open, if you get a error message make sure the OQS is installed and running on the database.

Note: If you have used the automated installation we have put the .rdl file on the `Documents\SQL Server Management Studio\Custom Reports` folder.