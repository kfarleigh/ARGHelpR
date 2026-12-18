## December 18th, 2026

Apologies for the relatively quick resubmission. A reviewer identified a bug in one of the functions (`identify_argcandidates_shared`), which we corrected. 

## R CMD check results

0 errors | 0 warnings | 0 notes

## November 13th, 2026

### CRAN Submission comments

Thank you for your time and comments! Apologies for not roxygenising the previous submission.

```
All your examples are wrapped in \donttest{} and therefore do not get
tested.

Please unwrap the examples if that is feasible and if they can be
executed in < 5 sec for each Rd file or create additionally small toy
examples to allow automatic testing.
```

I have run `devtools::document()` to ensure that the updated examples (without `\donttest{}`) are present.

```
Since you are using 'roxygen2', please make sure to add a @return-tag in
the corresponding .R-file and re-roxygenize() your .Rd-files.
```

I have checked the .R files for @return-tags and re-roxygenized() them.

## October 27th, 2026 

### CRAN Submission comments

Thank you for your time and comments!

```
Please reduce the length of the title to less than 65 characters.
```

I have reduced the length of the title to 55 characters (with spaces).

```
Please always write package names, software names and API (application
programming interface) names in single quotes in title and description.
e.g: --> 'ARGHelpR'
```

I have written ARGHelpR in single quotes in the description. 

```
All your examples are wrapped in \donttest{} and therefore do not get
tested.

Please unwrap the examples if that is feasible and if they can be
executed in < 5 sec for each Rd file or create additionally small toy
examples to allow automatic testing.
``` 

I have removed the \donttest{} from the four functions that calculate statistics. 

```
Please choose a more meaningful vignette title.
```

I have changed the title to `Introduction to ARGHelpR`. 

```
Please fix and resubmit.
```

Done, thank you again! 

## R CMD check results

0 errors | 0 warnings | 0 notes



## October 15th, 2026

## R CMD check results

0 errors | 0 warnings | 1 note

* This is a new release.
