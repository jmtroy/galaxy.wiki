# Galaxy 101-1: The first thing you should try

In this very simple example we will introduce you to bare basics of Galaxy:

* Getting data from UCSC
* Performing simple data manipulation
* Understanding Galaxy's History system
* Creating and editing workflows
* Applying workflows to your data
* You can watch a step-by-step explanation of this entire tutorial here.

## What are we trying to do?

Suppose you get the following question: ` Mom (or Dad) ... Which coding exon has the highest number of single nucleotide polymorphisms on chromosome 22?`.  You think to yourself "Wow! This is a simple question ... I know exactly where the data is (at UCSC) but how do I actually compute this?" The truth is, there is really no straightforward way of answering this question in a time frame comparable to the attention span of a 7-year-old. Well ... actually there is and it is called Galaxy. So let's try it...

## 0. Organizing your windows and setting up Galaxy account

### 0.0. Getting your display sorted out

To get the most of this tutorial open two browser windows. One you already have (it is this page). To open the other, **right** click [this link](http://usegalaxy.org) and choose "Open in a New Window" (or something similar depending on your operating system and browser):

![open in a new window](http://galaxy.psu.edu/galaxy101/newWindow.png)

Then organize your windows as something like this (depending on the size of your monitor you may or may not be able to organize things this way, but you get the idea):

![Windows side by side](https://galaxyproject.org/galaxy101/twoScreens.png)

### 0.1. Setting up Galaxy account
Go to the **User** link at the top of Galaxy interface and choose **Register** (unless of course you already have an account):

![register](http://galaxy.psu.edu/galaxy101/register.png)

Then enter your information and you're in!

## 1. Getting data from UCSC
### 1.0. Getting coding exons
First thing we will do is to obtain data from UCSC by clicking **Get Data -> UCSC Main**:

![get data from UCSC](http://galaxy.psu.edu/galaxy101/getDataUCSC.png)

You will see UCSC Table Browser interface appearing in your browser window:

![UCSC genes](http://galaxy.psu.edu/galaxy101/ucscGenes.png)

Make sure that your settings are exactly the same as shown on the screen (in particular, **position** should be set to "chr22", **output format** should be set to "BED - browser extensible data", and "Galaxy" should be checked within the **Send output to** option). Click **get output** and you will see the next screen:

![UCSC ganes 2](http://galaxy.psu.edu/galaxy101/ucscGenes2.png)

here make sure **Create one BED record per:** is set to "Coding Exons" and click **Send Query to Galaxy** button. After this you will see your first History Item in Galaxy's right pane. It will go through gray (preparing) and yellow (running) states to become green:

![First history item](http://galaxy.psu.edu/galaxy101/firstHistoryItem.png)

##1.1. Getting SNPs

Now is the time to obtain SNP data. This is done almost exactly the same way. First thing we will do is to again click on **Get Data -> UCSC Main**:

![get data from UCSC](http://galaxy.psu.edu/galaxy101/getDataUCSC.png)

but now change **group** to "Variation":

![Variation](http://galaxy.psu.edu/galaxy101/variation.png)

so that the whole page looks like this:

![UCSC SNPs](http://galaxy.psu.edu/galaxy101/ucscSNPs.png)

click get output and you should see this:

![UCSC SNPs 2](http://galaxy.psu.edu/galaxy101/ucscSNPs2.png)

where you need to make sure that **Whole Gene** is selected ("Whole Gene" here really means "Whole Feature") and click **Send Query to Galaxy** button. You will get your second item in the history:

![Second history item](http://galaxy.psu.edu/galaxy101/secondHistoryItem.png)

Now we will rename the two history items to "Exons" and "SNPs" by clicking on the Pencil icon adjacent to each item. Also we will rename history to "Galaxy 101 (2015)" (or whatever you want) by clicking on **Unnamed history** so everything looks like this:

![Rename](http://galaxy.psu.edu/galaxy101/rename.png)

## 2. Finding Exons with the highest number of SNPs
### 2.0. Joining exons with SNPs
Let's remind ourselves that our objective was to find which exon contains the most SNPs. This first step in answering this question will be joining exons with SNPs (a fancy word for printing exons and SNPs that overlap side by side). This is done using **Operate on Genomics Intervals -> Join** tool:

![Join](http://galaxy.psu.edu/galaxy101/join.png)

make sure your **Exons** are first and **SNPs** are second and click **Execute**. You will get the third history item:

![Third history item](http://galaxy.psu.edu/galaxy101/thirdHistoryItem.png)

which will contain the following data (showing just one row):

`chr22	15528158	15529139	uc011agd.3_cds_0_0_chr22_15528159_f	0	+	chr22	15528374	15528375	rs567527834	0	-`

`chr22	15528158	15529139	uc011agd.3_cds_0_0_chr22_15528159_f	0	+	chr22	15528308	15528309	rs200358901	0	-`

`chr22	15528158	15529139	uc011agd.3_cds_0_0_chr22_15528159_f	0	+	chr22	15528266	15528267	rs545236550	0	-`

`chr22	15528158	15529139	uc011agd.3_cds_0_0_chr22_15528159_f	0	+	chr22	15528178	15528179	rs200562384	0	-`

Let's take a look at this dataset. The first six columns correspond to exons. The last six correspond to SNPs. You can see that exon with ID `uc011agd.3_cds_0_0_chr22_15528159_f` contains four SNPs with IDs rs567527834, rs200358901, rs545236550, and rs200562384. 

## 2.1. Counting the number of SNPs per exon
Above we've seen that exon `uc011agd.3_cds_0_0_chr22_15528159_f` is repeated four times in the above dataset. Thus we can easily compute the number of SNPs per exon by simply counting the number of repetitions of name for each exon. This can be easily done with the **Join, Subtract, and Group -> Group** tool:

![Group](http://galaxy.psu.edu/galaxy101/group1.png)

choose column 4 by selecting "c4" in **Group by** column. Then click on **Add new Operation** and make sure the interface looks exactly as shown below:

![Group2](http://galaxy.psu.edu/galaxy101/group2.png)

click **Execute**. Your history will look like this:
![Fourth history item](http://galaxy.psu.edu/galaxy101/fourthHistoryItem.png

if you look at the above image you will see that the result of grouping (dataset #4) contains two columns. This first contains the exon name while the second shows the number of times this name has been repeated in dataset #3. 

## 2.3. Sorting exons by SNP count
To see which exon has the highest number of SNPs we can simply sort the dataset #4 on the second column in descending order. This is done with **Filter and Sort -> Sort**:

![Sort](http://galaxy.psu.edu/galaxy101/sort.png)

This will generate the fifth history item:

![Fifth history item](http://galaxy.psu.edu/galaxy101/fifthHistoryItem.png)

and you can now see that the highest number of SNPs per exon is 63. 

## 2.4. Selecting top five
Now let's select top five exons with the highest number of SNPs. For this we will use **Text Manipulation -> Select First** tool:

![Select first](http://galaxy.psu.edu/galaxy101/selectFirst.png)

Clicking **Execute** will produce the sixth history item that will contain just five lines:

![Sixth history item](http://galaxy.psu.edu/galaxy101/sixthHistoryItem.png)

## 2.5. Recovering exon info and displaying data in genome browsers
Now we know that in this dataset the five top exons contain between 26 and 63 SNPs. But what else can we learn about these? To know more we need to get back the positional information (coordinates) of these exons. This information was lost at the grouping step and now all we have is just two columns. To get coordinates back we will match the names of exons in dataset #6 (column 1) against names of the exons in the original dataset #1 (column 4). This can be done with **Join, Subtract and Group -> Compare two Queries** tool (note the settings of the tool in the middle pane):

![Compare](http://galaxy.psu.edu/galaxy101/compare.png)

this adds the seventh dataset to the history:

![Seventh history item](http://galaxy.psu.edu/galaxy101/seventhHistoryItem.png)

The best way to learn about these exons is to look at their genomic surrounding. There is really no better way to do this than using genome browsers. Because this analysis was performed on "standard" human genome (`hg38` in this case), you have two choices - [UCSC Genome Browser](http://genomes.ucsc.edu) and [IGV](https://www.broadinstitute.org/igv/):

http://galaxy.psu.edu/galaxy101/browsers.png

For example, clicking on **display at UCSC main** will show something like this:

http://galaxy.psu.edu/galaxy101/ucsc.png

## 3. Understanding histories
In Galaxy your analyses live in histories such as this one:

http://galaxy.psu.edu/galaxy101/seventhHistoryItem.png

Histories can be very large, you can have as many histories as you want, and all history behavior is controlled by the ![refresh](http://galaxyproject.org/galaxy101/fa-refresh.png), ![cog](http://galaxyproject.org/galaxy101/fa-cog.png), and ![refresh](http://galaxyproject.org/galaxy101/fa-columns.png) buttons on the top of the History pane:

![History detail](http://galaxyproject.org/galaxy101/historyDetail.png)

The ![refresh](http://galaxyproject.org/galaxy101/fa-refresh.png) simply refreshes the history. The ![cog](http://galaxyproject.org/galaxy101/fa-cog.png) button gives you access to myriad of history-specific options:

![History options](http://galaxy.psu.edu/galaxy101/historyOptions.png)

Many of the options here are self-explanatory. If you create a new history, your current history does not disappear. If you would like to list all of your histories just choose **Saved Histories** and you will see a list of all your histories in the center pane:

![History list](http://galaxy.psu.edu/galaxy101/historyList.png)

Yet there is a better way to look for all your histories. This is what the ![refresh](http://galaxyproject.org/galaxy101/fa-columns.png) button is for. It allows you to browse and move datasets across histories:

![History list](http://galaxyproject.org/galaxy101/multiHistoryView.png)

Here, the current history is on the left (**Galaxy 101 (2015)**) and your (or mine in this case) other histories are displayed to the right of the current history. These can be ordered in a variety of ways by clicking the **...** button:

![History list](http://galaxyproject.org/galaxy101/orderingHistories.png)

You can also scroll sideways using trackpad gestures, move datasets across histories by simply clicking and dragging, and search for histories and individual datasets. This interface also allows you to switch to any existing history (i.e., making it current). Click **Done** once you're done.

## 4. Converting histories into workflows
One of the history options listed above is very special. It allows you to easily convert existing histories into an  analysis workflows. Why would you want to create a workflows out of a history? To redo the analysis again with minimal clicking! 

### 4.0. Extracting a workflow
Lets take a look at the history again:

![Collapsed history](http://galaxy.psu.edu/galaxy101/historyCollapsed.png)

You can see that this history contains all steps of our analysis. So by building this history we have actually created a complete record of our analysis with Galaxy preserving all parameter settings applied at every step. Wouldn't it be nice to just convert this history into a workflow that we'll be able to execute again and again? This can be done by clicking on the ![cog](http://galaxyproject.org/galaxy101/fa-cog.png) button and selecting **Extract Workflow** option:

![Extract workflow](http://galaxy.psu.edu/galaxy101/extractWorkflow.png)

The center pane will change as shown below and you will be able to choose which steps to include/exclude and how to name the newly created workflow. In this case I named it `galaxy101-2015`:

![Create workflow](http://galaxy.psu.edu/galaxy101/createWorkflow.png)

once you click **Create Workflow** you will get the following message: "Workflow 'galaxy101-2015' created from current history. You can **edit** or **run** the workflow". 

### 4.1. Opening workflow editor

Let's click **edit** (if you click something else and the message in the center page disappears, you can always access all your workflows including the one you just created using the **Workflow** link on top of Galaxy interface). This will open Galaxy's workflow editor (to get this view I clicked the arrow at the lower left corner of the screen, which collapsed the tool pane of the Galaxy interface). It will allow you to examine and change settings of this workflow as shown below. Note that the box corresponding to the **Select First** tool is selected (highlighted with the blueish border) and you can see parameters of this tool on the right pane. This is how you can view and change parameters of all tools involved in the workflow:

![Workflow editor](http://galaxy.psu.edu/galaxy101/wfEditor.png)

### 4.2. Hiding intermediate steps
Among multiple things you can do with workflows I will just mention one. When workflow is executed one is usually interested in the final product and not in the intermediate steps. These steps can be hidden by mousing over a small asterisk in the lower right corner of every tool:

![Hide step](http://galaxy.psu.edu/galaxy101/hideStep.png)

Yet there is a catch. In a newly created workflow all steps are hidden by default and the default behavior of Galaxy is that if all steps of a given workflow are hidden, then nothing gets hidden in the history. This may be counterintuitive, but this is done to decrease the amount of clicking if you do want to hide some steps. So in our case if we want to hide all intermediate steps with the exception of the last one we will click that asterisk in last step of the workflow:

![Last step](http://galaxy.psu.edu/galaxy101/lastStep.png)

Once you do this the representation of the workflow in the bottom right corner of the editor will change with the last step becoming orange. This means that this is the only step, which will generate a dataset visible in the history:

![Workflow Overview](http://galaxy.psu.edu/galaxy101/workflowOverview.png)

### 4.3. Renaming inputs
Right now both inputs to the workflow look exactly the same. This is a problem as will be very confusing which input should be **Exons** and which should be **SNPs**:

![Naming inputs 1](http://galaxy.psu.edu/galaxy101/namingInputs1.png)

One the image above you will see that the top input dataset (the one with the blue border) connects to the **Join tool** first, so it must correspond to the exon data. If you click on this box (in the image above it is already clicked on because it is outlined with the blue border) you will be able to rename the dataset in the right pane:

![Rename Exons](http://galaxy.psu.edu/galaxy101/renameExons.png)

Then click on the second input dataset and rename it "Features" (this would make this workflow a bit more generic, which will be useful later in this tutorial):

![Rename features](http://galaxy.psu.edu/galaxy101/renameFeatures.png)

### 4.4. Renaming outputs
Finally let's rename the workflow's output. For this:

* click on the last dataset (**Compare two Queries**)
* scroll down the rightmost pane and click on ![add action](http://galaxy.psu.edu/galaxy101/addAction.png)
* Type `Top Exons` in the **Rename dataset** text box:

![Top 5](http://galaxy.psu.edu/galaxy101/top5.png)

### 4.5. Setting parameters "at runtime"
What we are trying to do here is do design a generic workflow. This means that time to time you will need to change parameters within this workflow. For instance, in this tutorial we were selecting 5 exons containing the highest number of SNPs. But what if you need to select 10? Thus it makes sense to leave these types of parameters adjustable. 

### 4.6. Save! It is important...
Now let's save the changes we've made by clicking ![cog](http://galaxyproject.org/galaxy101/fa-cog.png) and selecting Save:

![wfSave](http://galaxy.psu.edu/galaxy101/wfSave.png)

## 5. Run workflow on whole genome data
Now that we have a workflow, let's do something grand like, for example, finding exons with the highest number of repetitive elements across the entire human genome. 

### 5.0. Create a new history

First go back into analysis view by clicking **Analyze Data** on top of the Galaxy's interface. Now let's create a new history by clicking ![cog](http://galaxyproject.org/galaxy101/fa-cog.png) and selecting **Create New**:

![Create new history](http://galaxy.psu.edu/galaxy101/createNewHistory.png)

### 5.1. Get Exons
Now let's get coding exons for the entire genome by going to **Get Data -> UCSC Main** and setting up parameters as shown below. Note that this time `region` radio button is set to **genome**:

![Get all genes](http://galaxy.psu.edu/galaxy101/getAllGenes.png)

Click **get output** and you will get the next page (if it looks different from the image below, go back and make sure `output format` is set to **BED - browser extensible format**):

![Get exons](http://galaxy.psu.edu/galaxy101/ucscGenes2.png)

Choose **Coding exons** and click **Send query to Galaxy**.

## 5.2. Get Repeats
Go again to **Get Data -> UCSC Main** and make sure the following settings are selected (in particular `group` = **Repeats** and `track` = **RepeatMasker**):

![All repeats](http://galaxy.psu.edu/galaxy101/allRepeats.png)

Click **get output** and you will get the next page (if it looks different from the image below, go back and make sure `output format` is set to **BED - browser extensible format**):

![All repeats 2](http://galaxy.psu.edu/galaxy101/allRepeats2.png)

Select **Whole gene** and click **Send Query to Galaxy**.

### 5.3. Start the Workflow
At this point you will have two items in your history - one with exons and one with repeats. These datasets are large (especially repeats) and it will take some time for them to become green. Luckily you do not have to wait as Galaxy will automatically start jobs once uploads have ended. So nothing stops us from starting the workflow we have created. First, click on the **Workflow link** at the top of Galaxy interface, mouse over **galaxy101-2015**, click, and select **Run**. Center pane will change to allow you launching the workflow. Select appropriate datasets for `Repeats` and `Exon` inputs as shown below, scroll down, and click Run workflow:

![Launch workflow](http://galaxy.psu.edu/galaxy101/launchWorkflow.png)

Once workflow has started you will initially be able to see all its steps. Note that you are joining all exons with all repeats, so naturally this will take some time:

![Launched workflow](http://galaxy.psu.edu/galaxy101/launchedWorkflow.png)

### 5.4. Get coffee
As we mentioned above this will take some time, so go get coffee. At last you will see this:

![Final view](http://galaxy.psu.edu/galaxy101/final.png)

## 6. We did not fake this:
The two histories and the workflow described in this page are accessible directly from this page below:

* History [**Galaxy 101 (2015)**](https://usegalaxy.org/u/aun1/h/galaxy-101-2015)
* History [**Exons vs. Repeats**](https://usegalaxy.org/u/aun1/h/exons-vs-repeats-2015)
* Workflow [**Galaxy 101-2015**](https://usegalaxy.org/u/aun1/w/galaxy101-2015)

## 7. If things don't work...
...you need to complain. Use [Galaxy's BioStar Channel](https://usegalaxy.org/biostar/biostar_redirect) to do this. 

## The End

















