Welcome to the unittest-with-talend wiki!

# Job description:
## Full design:
![image](https://user-images.githubusercontent.com/19587520/227854582-32e8beaa-eecf-43c3-8205-1ee48bfb1252.png)

Mapping a main input flow with a lookup input flow where main input flow contains records which are new and modified. Whereas, the lookup input flow have data which are already processed. The processed records have status - "BILLED", "CREATED" and "UPDATED".

This job should only output those items (from the main input flow) which are not billed but updated, and the items which are newly created.

**Additional Info:** unique row and sorting row are applied on the column - "item_id"

## Inside tRowGenerator_1 (incoming item stream):
![image](https://user-images.githubusercontent.com/19587520/227857669-4fd4ecf2-2b90-4756-aaed-59c5f677e6c4.png)
## Inside tRowGenerator_2 (Billed items):
![image](https://user-images.githubusercontent.com/19587520/227860027-5352eb2f-20c0-4713-b3cb-ab02acd731b1.png)
## Inside tRowGenerator_3 (created items):
![image](https://user-images.githubusercontent.com/19587520/227860204-d3e39ad2-9622-46a2-9772-b9b5f853bda7.png)

## Inside tMap_1
![image](https://user-images.githubusercontent.com/19587520/227856549-e5d3c2da-3cbc-4ea2-9a3f-cfbc8dbced09.png)

## Run job:
![image](https://user-images.githubusercontent.com/19587520/227857105-bd7802ed-1e80-431c-8c9e-756c16a0bf7e.png)
![image](https://user-images.githubusercontent.com/19587520/227857247-afea2a3a-20de-450b-b5eb-540ac24024a2.png)

# Create Test Case:
## Step 1:
![image](https://user-images.githubusercontent.com/19587520/227860885-231b9465-db4f-4a61-aee2-e21550ecdba3.png)
## Step 2:
![image](https://user-images.githubusercontent.com/19587520/227861095-592f9a49-eeed-4899-9967-8f5bb735a417.png)

Press Finish. Talend studio will create a TestCase skeleton automatically.
# Reorganize components (For better visibility):
![image](https://user-images.githubusercontent.com/19587520/227862590-f75edb76-d776-408c-905a-477d0341e88a.png)

Save after doing the changes.
# Add test instances:
Go to configuration tab and open Test Case tab.
Click input_file1 located under testcase-->Default and choose first input file using the file browser. Repeat the process for input_file2, reference_file1 and reference_file2. The reference files are the result outputs which this test case uses to compare to get the expected result.

![image](https://user-images.githubusercontent.com/19587520/227864605-b217d6cd-0236-4c26-97db-250f7d8f8e7e.png)

One can add more testcase instances by right-clicking on testcase-->Add Instance. To add test datafiles right-click on the instance name (e.g. Test Instance #1) and Add TestData once the test instance is created. Save and go to the next step to run the test.
# Run test:
Right click on the instance (Default) and press Run Instance.

![image](https://user-images.githubusercontent.com/19587520/227868042-b596897e-2260-4062-8386-3468f2ffccdd.png)

# Result Analysis
Now if I change the reference_file2 (output2) with some wrong value and run the test again, there will be one failure.

![image](https://user-images.githubusercontent.com/19587520/227869434-dec84f87-aacd-4ca0-a8fd-bd7387a95e46.png)
