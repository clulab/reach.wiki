## Step 1: Prepare your input and output directories

Let's create a directory for our input.  Input can be an `nxml` file, raw text (i.e., a file with the `.txt` extension), or a `.tsv` file in our custom format.

```bash
mkdir -p path/to/my/input/directory
```

## Step 2: Retrieve papers 

Let's retrieve the `nxml` for PMC1234 and PMC1235.  We'll use [a python script](https://gist.github.com/myedibleenso/f233359445461a71ad37017393fe921f) to do this.

```bash
wget https://gist.githubusercontent.com/myedibleenso/f233359445461a71ad37017393fe921f/raw/982275ad8d5070e8c0bc5c07edcfec1cd804c611/fetch_nxml.py

python fetch_nxml.py --pmcids PMC1234 PMC1235

mv *.nxml path/to/my/input/directory/
```

## Step 3: Configure `application.conf`

_NOTE: This section assumes you've already cloned the `REACH` repository locally (`git clone https://github.com/clulab/reach.git`)._

Before running things, there are a few properties that may need to be updated in the project's config file.  You can find the [`application.conf`](https://github.com/clulab/reach/blob/master/main/src/main/resources/application.conf) file at `reach/main/src/main/resources/application.conf` 

- `papersDir`
  - set this property to whatever you're using for `path/to/my/input/directory`

- `outDir`
  - set this property to whatever you're using for `path/to/my/output/directory`
  - if this directory doesn't already exist, it will be created at runtime

- `outputType`
  - the output format to target for export of results.  We recommend "fries" or "arizona"
  - "fries" will produce a series of `.json` files for each paper
  - "arizona" will produced a column-based output file for each paper in [the format described in this document](https://docs.google.com/document/d/1lJu3Nbn_iayp7c82IIhmH4ghAx_MowVNwaVHcEOh_YI/edit?usp=sharing)

- `threadLimit`
  - Use this to specify the number of papers to attempt to process in parallel

### Additional properties

- `withAssembly`
  - setting this to true will signal inclusion of causal precedence (i.e., reaction A causally precedes reaction B) information in the output

- `logging.logfile`
  - specify the path where the log file should be written

- `ignoreSections`
  - a list of paper sections that should be ignored when processing the input papers.  In order to be ignored, these strings must match the relevant fields in the `nxml` or `tsv` input files exactly

## Step 4: Run `ReachCLI`

```scala
sbt "run-main org.clulab.reach.ReachCLI"
```