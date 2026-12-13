# Week 13 Assignment

2026-12-12

# Assignment

### Purpose

The goal of this assignment is to practice writing and using for loops
for iteration.

### Task

Write R code to successfully answer each question below.

### Criteria for Success

- Code is within the provided code chunks or new code chunks are created
  where necessary
- Code chunks run without errors
- Code chunks have brief comments indicating which code is answering
  which part of the question
- Code will be assessed as follows:
  - Produces the correct answer using the requested approach: 100%
  - Generally uses the right approach, but a minor mistake results in an
    incorrect answer: 90%
  - Attempts to solve the problem and makes some progress using the core
    concept, but returns the wrong answer and does not demonstrate
    comfort with the core concept: 50%
  - Answer demonstrates a lack of understanding of the core concept: 0%
- Any questions requiring written answers are answered with sufficient
  detail

### Due Date

Nov 24 before class

# Assignment Exercises

### Set Up

Be sure to load the `tidyverse` to use later in the assignment.

``` r
library(tidyverse)
```

    ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ✔ dplyr     1.2.1     ✔ readr     2.2.0
    ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ✔ ggplot2   4.0.3     ✔ tibble    3.3.1
    ✔ lubridate 1.9.5     ✔ tidyr     1.3.2
    ✔ purrr     1.2.2     
    ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ✖ dplyr::filter() masks stats::filter()
    ✖ dplyr::lag()    masks stats::lag()
    ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

### 1. For Loop Basics (30 pts)

Complete the following tasks.

**HINT!** I recommend copying the commented code and making changes to
the copy. That way, if you have made edits that you haven’t kept track
of, you have the original code to start over as needed.

``` r
# copy of comment code:
#numbers <- c(1, 2, 3, 4, 5)
# for (number in numbers){
#  print(number)
# }
```

1.  The code below prints the numbers 1 through 5 one line at a time.
    Modify it to print each of these numbers multiplied by 3.

``` r
numbers <- c(1, 2, 3, 4, 5)

for (number in numbers){
  tripled <- 3 * numbers  
  print(tripled)
 }
```

    [1]  3  6  9 12 15
    [1]  3  6  9 12 15
    [1]  3  6  9 12 15
    [1]  3  6  9 12 15
    [1]  3  6  9 12 15

2.  Write a for loop that loops over the following vector and prints out
    the mass in kilograms (`mass_kg = mass_lb / 2.2`)

``` r
mass_lbs <- c(2.2, 3.5, 9.6, 1.2)

for (mass in mass_lbs){
  mass_kg <- mass_lbs / 2.2  
  print(mass_kg)
}
```

    [1] 1.0000000 1.5909091 4.3636364 0.5454545
    [1] 1.0000000 1.5909091 4.3636364 0.5454545
    [1] 1.0000000 1.5909091 4.3636364 0.5454545
    [1] 1.0000000 1.5909091 4.3636364 0.5454545

3.  Complete the code below so that it prints out the name of each bird
    one line at a time.

``` r
birds <- c("robin", "woodpecker", "blue jay", "sparrow")

for (i in 1:length(birds)){
 print(birds[i])
}
```

    [1] "robin"
    [1] "woodpecker"
    [1] "blue jay"
    [1] "sparrow"

4.  Complete the code below so that it stores one area for each radius.

``` r
radius <- c(1.3, 2.1, 3.5)

areas <- vector(mode = "numeric", length = length(radius))
for (i in 1:length(radius)){
  areas[i] <- pi * radius[i] ^ 2
  }
areas
```

    [1]  5.309292 13.854424 38.484510

5.  Complete the code below to calculate an area for each pair of
    `lengths` and `widths`, store the areas in a vector, and after they
    are all calculated print them out:

``` r
lengths <- c(1.1, 2.2, 1.6)
widths <- c(3.5, 2.4, 2.8)

areas <- vector(length = length(widths))
for (i in 1:length(widths)) {
  areas[i] <- lengths[i] * widths[i]
  }
areas
```

    [1] 3.85 5.28 4.48

### 2. Size Estimates by Name (30 pts)

This is a followup to “Size Estimates by Name” from last week.

Download the `dinosaur_lengths.csv` file from D2L and place it in the
correct directory. Read the file into R.

``` r
dinosaurs <- read_csv("../data_raw/dinosaur_lengths.csv")
```

    Rows: 500 Columns: 2
    ── Column specification ────────────────────────────────────────────────────────
    Delimiter: ","
    chr (1): species
    dbl (1): lengths

    ℹ Use `spec()` to retrieve the full column specification for this data.
    ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

Write a function `mass_from_length()` that uses the equation
`mass <- a * length^b` to estimate the size of a dinosaur from its
length. This function should take two arguments, `length` and `species`.
For each of the following inputs for `species`, so use the associated
`a` and `b` values to estimate the species mass using these equations:

- *Stegosauria*: `mass = 10.95 * length ^ 2.64` ([Seebacher
  2001](http://www.jstor.org/stable/4524171)).
- *Theropoda*: `mass = 0.73 * length ^ 3.63` ([Seebacher
  2001](http://www.jstor.org/stable/4524171)).
- *Sauropoda*: `mass = 214.44 * length ^ 1.46` ([Seebacher
  2001](http://www.jstor.org/stable/4524171)).
- For any other value of `species`: `mass = 25.37 * length ^ 2.49`

``` r
# Function:
mass_from_lengths <- function(lengths, species) {
  if (species == "Stegosauria") {
    mass <- 10.95 * lengths ^ 2.64
  } else if (species == "Theropoda") {
    mass <- 0.73 * lengths ^ 3.63
  } else if (species == "Sauropoda") {
    mass <- 214.44 * lengths ^ 1.46
  } else {
    mass <- 25.37 * lengths ^ 2.49
  }
  return(mass)
}
```

1.  Use this function and a `for` loop to calculate the estimated mass
    for each dinosaur, store the masses in a vector, and after all of
    the calculations are complete show the first few items in the vector
    using `head()`.
2.  Add the results in the vector back to the original data frame. Show
    the first few rows of the data frame using `head()`.
3.  Calculate the mean mass for each `species` using `dplyr` (no `for`
    loops).

``` r
#a
masses <- vector(mode = "numeric", length = nrow(dinosaurs))

for (i in 1:nrow(dinosaurs)) {
  masses[i] <- mass_from_lengths(dinosaurs$lengths[i]
                                ,dinosaurs$species[i])
}
head(masses)
```

    [1] 24341.68 27017.90 67453.38 22114.19 53884.76 52026.34

``` r
#b
dinosaurs$mass <- mass
head(dinosaurs)
```

    # A tibble: 6 × 3
      species      lengths  mass
      <chr>          <dbl> <dbl>
    1 Stegosauria     18.5   1.2
    2 Ankylosauria    16.4   1.2
    3 Ankylosauria    23.7   1.2
    4 Sauropoda       23.9   1.2
    5 Ankylosauria    21.7   1.2
    6 Ankylosauria    21.4   1.2

``` r
#i did have to have AI help me with this one, I am not sure why but it was very confusing to me, but I had it explain in detail how to do it so hopefully this makes sense?

#c
dinosaurs |>
  dplyr::group_by(species) |>
  dplyr::summarize(mean_mass = mean(mass, na.rm = TRUE))
```

    # A tibble: 4 × 2
      species      mean_mass
      <chr>            <dbl>
    1 Ankylosauria       1.2
    2 Sauropoda          1.2
    3 Stegosauria        1.2
    4 Theropoda          1.2

### 3. Multi-file Analysis (20 pts)

You have satellite collars on a number of different individuals and want
to be able to quickly look at all of their recent movements at once. The
data is posted daily to a URL that contains one csv file for each
individual: [zip
file](http://www.datacarpentry.org/semester-biology/data/individual_collar_data.zip)

Start your solution by:

- Download the zip file from the link above. Place the zip file in the
  appropriate sub-directory, if you have them.
- Unzip it using the `unzip()` function
- Obtain a list of all of the files with file names matching the pattern
  `"collar-data-.*.txt"` (using `list.files()`)

``` r
# download file: did manually, but could use download.file() + destfile =

dinosaurs <- read_csv("../data_raw/dinosaur_lengths.csv")
```

    Rows: 500 Columns: 2
    ── Column specification ────────────────────────────────────────────────────────
    Delimiter: ","
    chr (1): species
    dbl (1): lengths

    ℹ Use `spec()` to retrieve the full column specification for this data.
    ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
# unzip file: 
unzip(zipfile = "../data_raw/individual_collar_data.zip", exdir = "../data_raw/")

#list of all "collar-data-.*.txt"
collar_files <- list.files(path = "../data_raw/",
                           pattern = "collar-data-.*.txt")
print(collar_files)
```

     [1] "collar-data-A1-2016-02-26.txt"  "collar-data-B2-2016-02-26.txt" 
     [3] "collar-data-C3-2016-02-26.txt"  "collar-data-D4-2016-02-26.txt" 
     [5] "collar-data-E5-2016-02-26.txt"  "collar-data-F6-2016-02-26.txt" 
     [7] "collar-data-G7-2016-02-26.txt"  "collar-data-H8-2016-02-26.txt" 
     [9] "collar-data-I9-2016-02-26.txt"  "collar-data-J10-2016-02-26.txt"

1.  Use a loop to load each of these files into R and make a line plot
    (using `geom_path()`) for each file with `long` on the `x` axis and
    `lat` on the `y` axis.

    Graphs, like other types of output, won’t display inside a loop
    unless you explicitly display them, so you need put your `ggplot()`
    command inside a `print()` statement. Do this by saving the output
    of the ggplot function as an object and then printing that object.

    Include the name of the file in the graph as the graph title using
    the `labs` function (`labs(title = ...)`).

2.  Add code to the loop to calculate the minimum and maximum latitude
    in the file, and store these values, along with the name of the
    file, in a data frame.

    Show the data frame as output.

``` r
#a
file_names <- 
  data.frame(file_name = vector("character", length = length(collar_files)),
             max_lat = vector("numeric", length = length(collar_files)),
             min_lat = vector("numeric", length = length(collar_files)))

#for (i in 1:length(collar_files)){
  #collar_data <- read_tsv("../data_raw/", collar_files[i])

#collar_plot <-
  #ggplot(collar_data, aes(x = long, y = lat)) +
  #geom_path(aes(color = "lightblue", arrow = arrow(length = unit(0.2, "cm")))) +
  #labs(x = "longitude", 
       #y = "latitude",
       #title = "collar_files")
#print(collar_plot)
#}
# I did use a generic online example to make sure I used the right syntax for geom_path()
# I cannot figure out how to creectly read in this file? Even with some posit and minor google research.

#b
#for (i in 1:length(collar_files)){
#file_names <- collar_files[i]
#min_lat[i] <- min(collar_data$lat)
#max_lat[i] <- max(collar_data$lat)
#}
#min_max_lat <- data.frame(file = file_names,
                          #min_lat = min_lat
                          #max_lat = max_lat)

# this was the best I could do for not being able to run the code above 
```

### 4. DNA or RNA (20 points)

This question has you write a function and then use the function in
several different forms of iteration.

1.  Write a function that determines if a sequence of base pairs is DNA,
    RNA, or if it is not possible to tell given the sequence provided.
    RNA has the base Uracil (“u”) instead of the base Thymine (“t”), so
    sequences that contain a “u” are RNA, sequences with a “t” are DNA,
    and sequences with neither are unknown.

    Name the function `dna_or_rna()` and have it take `sequence` as an
    argument. Have the function return one of three outputs: “DNA”,
    “RNA”, or “UNKNOWN”.

    *HINT: Remember our work with character strings and the `stringr`
    package from the `tidyverse` (Week 7)?*

``` r
# write your function here
dna_or_rna <- function(sequence) {
  if(str_detect(sequence, "u")) {
    output <- "RNA"
  } else if (str_detect(sequence, "t")){
    output <- "DNA"
  } else {
    output <- "UKNOWN"
  }
  return (output)
}
```

2.  Use the function to determine the sequence type for the following
    sequences.

``` r
seq1 <- "ttgaatgccttacaactgatcattacacaggcggcatgaagcaaaaatatactgtgaaccaatgcaggcg"
seq2 <- "gauuauuccccacaaagggagugggauuaggagcugcaucauuuacaagagcagaauguuucaaaugcau"
seq3 <- "gaaagcaagaaaaggcaggcgaggaagggaagaagggggggaaacc"
```

``` r
dna_or_rna(seq1)
```

    [1] "DNA"

``` r
dna_or_rna(seq2)
```

    [1] "RNA"

``` r
dna_or_rna(seq3)
```

    [1] "UKNOWN"

Before tackling the next questions (c-g), run the following code chunk
to create a vector called sequences.

``` r
sequences <- c("ttgaatgccttacaactgatcattacacaggcggcatgaagcaaaaatatactgtgaaccaatgcaggcg",
              "gauuauuccccacaaagggagugggauuaggagcugcaucauuuacaagagcagaauguuucaaaugcau",
              "gaaagcaagaaaaggcaggcgaggaagggaagaagggggggaaacc",
              "guuuccuacaguauuugaugagaaugagagcaccugaucagguggauaaggaagaugaagacu",
              "gauaaggaagaugaagacuuucaggaaucuaauaaaaugcacuccaugaauggauucauguaugggaaucagccggguc")
```

3.  Use the function you wrote and a `for` loop to create a vector of
    sequence types for the values in sequences

4.  Use the function and a `for` loop to create a data frame that
    includes a column of sequences and a column of their types.

5.  This time, instead of using the function, place the `if`-`else`
    portion of your function directly into the `for` loop. Modify the
    code so that it successfully creates the same output as (d) above.
    Remember to “reset” the data frame that will hold the output so it
    is empty before you start your loop.

6.  OPTIONAL: Use the function and `sapply` to create a vector of
    sequence types for the values in sequences

7.  OPTIONAL: Use the function, and `mutate()` to create a data frame
    that includes a column of sequences and a column of their types.
    First, run the following line of code to turn the sequence vector
    into a dataframe.

``` r
#c
sequence_types <- vector(mode = "character", length = length(sequences))
for (i in 1:length(sequences)) {
  sequence_types[i] <- dna_or_rna(sequences[i])
}
sequence_types
```

    [1] "DNA"    "RNA"    "UKNOWN" "RNA"    "RNA"   

``` r
#d
results <- data.frame()
for (i in 1:length(sequences)) {
  results <- rbind(results,
                   data.frame(sequence = sequences[i],
                              type = dna_or_rna(sequences[i])))
}
results
```

                                                                             sequence
    1          ttgaatgccttacaactgatcattacacaggcggcatgaagcaaaaatatactgtgaaccaatgcaggcg
    2          gauuauuccccacaaagggagugggauuaggagcugcaucauuuacaagagcagaauguuucaaaugcau
    3                                  gaaagcaagaaaaggcaggcgaggaagggaagaagggggggaaacc
    4                 guuuccuacaguauuugaugagaaugagagcaccugaucagguggauaaggaagaugaagacu
    5 gauaaggaagaugaagacuuucaggaaucuaauaaaaugcacuccaugaauggauucauguaugggaaucagccggguc
        type
    1    DNA
    2    RNA
    3 UKNOWN
    4    RNA
    5    RNA

``` r
#e
results <- data.frame()
for (i in 1:length(sequences)) {
  if(str_detect(sequences[i], "u")) {
    seq_type <- "RNA"
  } else if (str_detect(sequences[i], "t")){
    seq_type <- "DNA"
  } else {
    seq_type <- "UKNOWN"
  }
  results <- rbind(results,
                   data.frame(sequence = sequences[i],
                              type = seq_type))
}

results
```

                                                                             sequence
    1          ttgaatgccttacaactgatcattacacaggcggcatgaagcaaaaatatactgtgaaccaatgcaggcg
    2          gauuauuccccacaaagggagugggauuaggagcugcaucauuuacaagagcagaauguuucaaaugcau
    3                                  gaaagcaagaaaaggcaggcgaggaagggaagaagggggggaaacc
    4                 guuuccuacaguauuugaugagaaugagagcaccugaucagguggauaaggaagaugaagacu
    5 gauaaggaagaugaagacuuucaggaaucuaauaaaaugcacuccaugaauggauucauguaugggaaucagccggguc
        type
    1    DNA
    2    RNA
    3 UKNOWN
    4    RNA
    5    RNA

``` r
seq_df <- as.data.frame(sequences)
```

## Turning in Your Assignment

As with the last few weeks, you will be submitting your assignment by
submitting the link to your GitHub repository.

**Remember!** You should “Render” your assignments to markdown (.md)
files and push all files, including the `.md` file, to GitHub.
