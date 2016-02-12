# Getting Started

The goal of this page is walk through the first setup and use of the CSIntel script for interacting with CrowdStrike's threat intelligence. 

## Download

You can download the latest version of this script [here](https://github.com/awhogan/CSIntel) by clicking the **download zip** button. 

After unzipping this file you will see the following files:

* CSIntel.py
* CSIntel.py.sha256
* Readme.md
* CSIntel.html
* csintel.ini

##Verification

The CSIntel.py.sha256 file is a text file containing the SHA-256 hash of the CSIntel.py file. You can verify the script's integrity by comparing it's hash to this file's text. On a Mac, for example, the command is:

`shasum -a 256 CSIntelpy`

##Documentation

You may read further documentation in two of these files. Readme.md contains documentation for the script, how to use it, and some examples on using it. You can also see this on the main Github page. CSIntel.html contains the same information but also the PyDoc documentation for the class object and the functions/methods it possesses. 

##Configuration

In order to query CrowdStrike's Threat Intelligence API you need your API customer ID and key. You can obtain these by logging into the threat intelligence portal. 

After authenticated to the Threat Intel web portal you can obtain your API ID and Key.

1. Click **User** in the upper right corner.
2. From your user settings click the **CrowdStrike API** tab.
3. Now copy your API ID and your API Key. You will need both. 

The next step is to add these fields to the csintel.ini configuration file. You saw above that the download comes with an example script. Edit this and you should see the following:

`[CrowdStrikeIntelAPI]
custid = ABCDEFG
custkey = HIJKLMNOP`

Edit this file and replace the string **ABCDEFG** with your API ID. Then replace **HIJKLMNOP** with your API key. Then save the file. 

Be default this script looks for this configuration file at ~/.csintel.ini. On a Mac or Linux system you can configure the script to automatically read your ID and Key by moving this file to that location with the following command:

`mv csintel.ini ~/.csintel.ini`

Now any time you run the CSIntel.py script it will automatically lookup your API ID and Key and use them - so you don't have to specify them every time. 

###Alternative Config

If you have configured a csintel.ini text file with your ID and Key in a different location you can tell the script the proper path and filename where it can find this information. To do this run the script with the -c or --config flag with the path and file name.

`CSIntel.ph -c Documents/SomeOtherFile.txt --day`

You can also specify the ID and Key as command line flags if you do not wish to use the configuration file. The --custid (or -i) flag allows you to specific the Customer ID and the --custkey (or -k) flag allow you to specify the Customer Key field. 

`CSIntel.py -i ABCDEFG -k HIJKLMNOP --day`

If you are using this method and wish to begin using the config file instead, you can tell the script to write these values with the --write (or -w) flag to the config file you specify (with the -c or --config flag). 

`CSIntel.py -i ABCDEFG -k HIJKLMNOP -c ~/.csintel.ini -w`

#Searching

Now that you have the CSIntel.py script setup you can start querying the data. There are a number of different search options, which are all specified in the documentation.  

To see this functionality try the `--day` option to pull all threat indicators that have been updated in the past 24 hours. 

`CSIntel.py --day`

This will return the past day's worth of updates in raw JSON format. 

You can also search by adversary actor.

`CSIntel.py --actor PUTTERPANDA`

Or cast a wider net to examine all actors who match the string.

`CSIntel.py --actors PANDA`

Instead you could also search my what stage of the kill-chain the indicator fits into.

`CSIntel.py --killchain c2`

Or search for indicators known to target a particular industry.

`CSIntel.py --target Retail`

#Output

All of the above search examples return the data found in JSON format. This is a very easy format for parsing and as such is ideal for integration. But this script includes a few output options to show more specific data as well. 

`CSIntel.py --day --out indicators`

This prints out the indicators pulled but also has the interesting feature of including any related indicators. One feature of CrowdStrike's threat intel is the metadata around the indicator can give you contextual information about it. Many included relations to other indicators. A particular RAT, for example, may be known to be relate to a particular adversary and known C2 domains. Those relations can be included here. 

`CSIntel.py --day --out hashes`

This will print a simplified list of each file hash returned by your search query. A single hash is listed on each line. This makes it very easy to integrate into any other tool that search for or take action by file hash. 

`CSIntel.py --day --out domains`

This will print a simplified list of each domain name returned by your search query. A single hash is listed on each line. This makes it very easy to integrate into any other tool that can block by domain. 

You can see in the documentation that you can also specify the output to print only IP addresses, Actors identified, or Reports that CrowdStrike has written related to those indicators. 