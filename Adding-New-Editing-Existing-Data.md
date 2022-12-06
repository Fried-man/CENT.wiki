If you're reading this, hopefully, you're at a point where you're ready to add in new viral data, or just trying to update existing data. This will be split into 3 sections, **Downloading New Data**, **Organizing New Data**, **Cleaning And Adding/Updating Data**.

# Downloading New Data
1. Go into the Virtual Machine DataProcessingMachine.
<br>
<img width="489" alt="Screen Shot 2022-12-05 at 10 29 13 PM" src="https://user-images.githubusercontent.com/29467345/205805995-5c631ae9-bae1-442d-b097-6080ab8193fa.png">
<br>
> You can see above that on the **Overview** page, you click **Connect>RDP**. This will make you download a file with the .rdp extension
> Load this file into Microsoft Remote Desktop. If you do not have it downloaded, look up the download for your machine.
> Once you have that done, it'll ask you for login information. 
<br>
Here is the login:

Username: **genomePost2133**
<br>
Password: **WBV9bzzGy48NKPe**
<br>
<br>

2. Once you're in, you should see a windows server instance.
<br>
<img width="60%" alt="Screen Shot 2022-12-05 at 10 36 14 PM" src="https://user-images.githubusercontent.com/29467345/205806900-df40a77d-88a8-444a-b64a-91319561bcaf.png">
<br>
<br>

Open up command prompt and make sure that you have cd to the E: directory. You can see in the image below how to do that
<img width="983" alt="Screen Shot 2022-12-05 at 10 37 47 PM" src="https://user-images.githubusercontent.com/29467345/205807051-e930e190-c132-488b-9c93-487d556d066e.png">

3. Look up [NCBI datasets documentation](https://www.ncbi.nlm.nih.gov/datasets/docs/v2/reference-docs/command-line/datasets/) to see how to see the datasets download. Normally they are formatted like:

```
datasets download virus genome taxon sars-cov-2
datasets download virus genome taxon sars-cov-2 --host human                 # If you want to limit the host to only humans
datasets download virus genome taxon sars-cov-2 --host dog --include protein
```

# Organizing New Data
<br>
1. After running a datasets download command, you will download a file called ncbi_datasets.zip
<br>
Unzip it and name the folder something useful, preferably after the virus. Ex.
<br>
<img width="60%" alt="Screen Shot 2022-12-05 at 10 45 00 PM" src="https://user-images.githubusercontent.com/29467345/205807852-82227b9f-60b4-4f61-bf9b-e022503f7ab0.png">

2. Copy the 4 files that you see at the top level of the E: drive:
<img width="80%" alt="Screen Shot 2022-12-05 at 10 47 57 PM" src="https://user-images.githubusercontent.com/29467345/205808166-b6cec9e6-b2c4-4d27-bc41-f9c66ef67228.png">
<br> 
<br>
Paste the 4 .ipynb files into the data subdirectory of the new data folder you have. It should look like this:
<br>
<img width="659" alt="Screen Shot 2022-12-05 at 10 49 00 PM" src="https://user-images.githubusercontent.com/29467345/205808289-cc551c7c-6b87-4c71-b440-3c1b79cfc067.png">
<br>
Now we're ready to clean

# Cleaning And Adding/Updating Data
1. Cleaning and adding/updating data has never been easier. You just need the run the following files in order:

```
# Jupyter notebook is already installed, so you can just called 'jupyter notebook' from the command prompt you already have opened,
# then run the files from there. You don't need to change anything on this step.
1. DataReportSplitter.ipynb    # This will create a new directory called accessions
2. GenomicDataSplitter.ipynb   # This will create a new directory called genomic_by_accesion
```

Your directory should now look like this:
<br>
<img width="650" alt="Screen Shot 2022-12-05 at 10 48 44 PM" src="https://user-images.githubusercontent.com/29467345/205808623-ec3c55d2-5155-413d-b8a8-de6d28862ade.png">

2. Now when running the final 2 .ipynb files, you will need to change something.
<img width="80%" alt="Screen Shot 2022-12-05 at 10 53 53 PM" src="https://user-images.githubusercontent.com/29467345/205808856-c423c0b8-0851-412b-909c-76bc64eaf8af.png">

> You can see here that the tableName variable is highlighted. That is the variable you need to change

Keep that in mind when running these files:

```
# Remember to change tableName to something useful.
1. DataReportToAzure.ipynb  # This will create and populate a new table called {tableName}_accessions
2. GenomicToAzure,ipynb     # This will create and populate a new table called {tableName}_genomes.
```

You are done!

If you have any questions or need any help, please contact me at maxtang2001@gmail.com. Remember to include that this is the genome project in the email.


