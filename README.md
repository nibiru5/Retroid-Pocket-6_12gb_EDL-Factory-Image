# **Retroid Pocket 6 (RP6) \- Factory Stock Restore Kit (12GB Model)**

This repository provides the maps, loaders, and instructions to restore a Retroid Pocket 6 (12GB RAM Model) to its factory software state using Qualcomm EDL (Emergency Download) mode.

## **⚠️ STRICT DISCLAIMER & ASSUMPTION OF RISK**

**USE AT YOUR OWN RISK.** This software and the associated firmware images are provided "as is," without warranty of any kind, express or implied.

* **NO GUARANTEE:** There is no guarantee that this process will work for your specific device or situation.  
* **RISK OF BRICKING:** Improper use of EDL tools can lead to permanent hardware damage ("bricking"). By proceeding, you acknowledge that you alone are responsible for the state of your device.  
* **LIABILITY:** Under no circumstances shall the author(s) or contributors be held liable for any damage, loss of data, or hardware failure resulting from the use of these files.  
* **COMMUNITY AID:** This kit is provided solely as a community resource to assist those who have already compromised their system software. It is not an official tool.

## **🛡️ PRIVACY & IDENTITY DATA**

This image is a **"Scrubbed"** factory rip intended to prevent identity cloning.

* **NO PERSONAL DATA:** The userdata partition was skipped during the rip.  
* **NO UNIQUE HARDWARE IDENTIFIERS:** Critical partitions containing your IMEI, Serial Number, and MAC addresses (persist, modemst1/2, fsg, fsc, etc.) are **NOT** included in this backup.  
* **IDENTITY PRESERVATION:** Because the unique partitions are omitted, this process is designed to utilize the existing hardware IDs already present on your device's storage.  
* **WIPE:** This process performs a full factory reset. All local data will be permanently erased.

## **📦 PACKAGE CONTENTS**

**Included in this GitHub Repo (The "Map"):**

* loaders/rp6\_loader.elf: The Firehose programmer for the Snapdragon 8 Gen 2\.  
* rawprogram\[0-5\].xml: The XML instruction sets for each Logical Unit (LUN).

**Required External Download (The "Data"):**

1. \[**Download the Partition Binaries (.bin archive)**\] (Insert Your Google Drive Link Here)  
2. [**The EDL Tool project**](https://github.com/bkerler/edl) (Required to interface with the device).

## **🛠 SETUP INSTRUCTIONS**

### **1\. Prepare the Software**

You must set up the EDL tool environment on your PC. It is recommended to use a Python virtual environment to avoid system conflicts.

\# 1\. Clone the tool  
git clone \[https://github.com/bkerler/edl\](https://github.com/bkerler/edl) edl\_tool

\# 2\. Create and activate a virtual environment  
python3 \-m venv .venv  
source .venv/bin/activate

\# 3\. Install requirements  
pip install pyusb pyserial

### **2\. Prepare the Files**

1. Download the partition binaries (.bin files) from the external link.  
2. Place all .bin files into the root of this repository folder (next to the .xml files). **Do not place them in subfolders.**

### **3\. Prepare the Device**

1. Power off the RP6.  
2. Hold **Volume Up \+ Volume Down** simultaneously.  
3. Plug the device into your PC while holding the buttons.  
4. The screen should stay **BLACK**. Your PC should detect it as Qualcomm HS-USB QDLoader 9008.

## **🚀 RESTORE PROCEDURE**

With the device in EDL mode and your virtual environment active, run the following command to begin the restoration.

**Linux (using sudo for USB access):**

sudo .venv/bin/python3 edl\_tool/edl.py w \--xml=rawprogram0.xml,rawprogram1.xml,rawprogram2.xml,rawprogram3.xml,rawprogram4.xml,rawprogram5.xml \--memory=ufs \--loader=loaders/rp6\_loader.elf

**Windows:**

python edl\_tool\\edl.py w \--xml=rawprogram0.xml,rawprogram1.xml,rawprogram2.xml,rawprogram3.xml,rawprogram4.xml,rawprogram5.xml \--memory=ufs \--loader=loaders/rp6\_loader.elf

## **⚖️ LICENSING & ATTRIBUTION**

* **Documentation:** MIT License.  
* **EDL Tool:** Created by [bkerler](https://github.com/bkerler/edl).  
* **Firehose Loader:** Proprietary binary sourced from community repositories (linux-next). Provided for compatibility only.

## **⏱ NOTE ON FIRST BOOT**

The device will format its internal storage on the first boot. The Retroid logo may stay on screen for **5–15 minutes**. **Do not interrupt this process.**