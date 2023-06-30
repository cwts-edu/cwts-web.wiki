This document describes common tasks of content editing.

## Newsletter

Newsletters are automatically populated from the list of files. The files are located in [`/public/docs/newsletter`](https://github.com/cwts-edu/cwts-web/tree/master/public/docs/newsletter). To publish a new issue, follow these steps:

1. Copy the new PDF file into [`/public/docs/newsletter`](https://github.com/cwts-edu/cwts-web/tree/master/public/docs/newsletter) folder.
2. Rename the file in the format newsletter-[year][issue]. Issue can be A, B, C or D, representing the 4 issues in each quarter.
3. In the root of the project, run

   ```sh
   npm run process-pdfs
   ```

   to generate a cover image for each PDF file.
4. The newsletter page should automatically list the new issue in the newsletter page. Follow the rest of workflow to commit the changes to the website.