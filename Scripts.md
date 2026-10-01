This page contains the R Studio scripts I used in my work. 

## **Packaginator**

- After using Linux I hate dependencies with a passion. As such, I wanted to spend as little time dealing with them as possible.

- I developed a simple script called Packaginator which automates the dependencies process. It installs pacman if necessary (pending user approval) and then reads from a dependencies list stored in the workspace as a plaintext file. This meant that as new packages were introduced to the pipeline, I simply had to update a single text file.

```
# packaginator: a script that installs/loads all dependencies via pacman

# first check if pacman itself is installed
if (!requireNamespace("pacman", quietly = TRUE)) {
  
  # if it isn't, ask the user for permission to install it
    if (interactive()) {
        user_response <- utils::askYesNo("The pacman package is not installed. May I install it now?")
      
        if (isTRUE(user_response)) {
          message("Installing 'pacman'...")
          install.packages("pacman")
          library(pacman)
        } else {
          stop("If you get any dependency errors then come back and say yes. ")
      }
    }
}

# feed pacman a dependencies list from a handy .txt file
dependencies_file <- "packages.txt"
if (file.exists(dependencies_file)) {
  packages <- readLines(dependencies_file)
  
# unleash packaginator !!
  pacman::p_load(char = packages)
} else {
  stop(paste("packages.txt not found :("))
}
```

## Data Collection

### refine_police_data.R

First, I collected [archival crime data](https://data.police.uk/data/archive/) from Greater Manchester Police. Due to a major ongoing digital infrastructure issue, full updates have been not been available for the last eight years. As such, I am using data spanning the period of June 2018 to June 2019. 

This was provided in a compressed archive containing monthly data from every regional force from August 2019 onwards. I used R to collect the relevant data in a new folder.

I saved the data in a subfolder of my workspace ("R Workspace/data/police_data"). 

Using the tidyverse package "fs", I defined my initial and destination directories ("base_dir" and "dest_dir") and had it create the latter. 
I then defined "all_folders" with list.dirs and defined "target_folders" as those between 2018_06 and 2019_05. 
I defined "manchester_files" as those in "target_folders" with "manchester" in the name and copied them to dest_dir. 
Finally, I included a file count to ensure that I had the three files from each month over a 12 month period.

```
# A script for extracting the relevant csv files from the police data archive

library(fs) 

# Define folder paths relative to the current RStudio workspace
base_dir <- file.path("data", "police_data")
dest_dir <- file.path("data", "manchester_csvs")

# Create destination folder if it isn't already there
if (!dir.exists(dest_dir)) dir.create(dest_dir, recursive = TRUE)

# Map out all the subfolders inside data/police_data
all_folders <- list.dirs(base_dir, full.names = TRUE, recursive = FALSE)

# Whittle all_folders down to folders between 2018-06 and 2019-06
target_folders <- all_folders[
  basename(all_folders) >= "2018-06" & basename(all_folders) <= "2019-05"
]

# Narrow those down further to only the ones that mention "manchester" in the filename
manchester_files <- list.files(
  path = target_folders,
  pattern = "(?i)manchester.*\\.csv$",
  full.names = TRUE
)

# Copy these over to the new folder
file.copy(from = manchester_files, to = dest_dir, overwrite = TRUE)

message("Success! I put ", length(manchester_files), " files into: ", dest_dir, ". ")
```

### join_streets_outcomes.R

I now had a folder with three separate .csv files for each month. One was for stop and search which, although potentially helpful separately, did not include common details such as a crime ID reference number. I read the remaining datasets into R using readr (along with purrr for bulk file processing and fs for parsing filenames), then used dplyr's "left_join" function to match them up them into a single dataframe along the "Crime ID" axis.

```
# a script to join reported instances of crime (found in the -street csvs) with their outcomes in a single dataframe (-outcomes csvs)

library(readr)
library(dplyr)
library(purrr)
library(fs)

# define the target directory
manchester_dir <- file.path("data", "manchester_csvs")

# load all the -street csvs into a single dataframe
street_df <- dir_ls(manchester_dir, glob = "*street.csv") %>% 
  map_dfr(read_csv, show_col_types = FALSE)

# do the same for the -outcome csvs
outcomes_df <- dir_ls(manchester_dir, glob = "*outcomes.csv") %>% 
  map_dfr(read_csv, show_col_types = FALSE)

# match them on the basis of the crime id column
crimes_with_outcomes <- street_df %>%
  left_join(
    outcomes_df %>% select(`Crime ID`, Outcome = `Outcome type`),
    by = "Crime ID",
    relationship = "many-to-many"
  )
```