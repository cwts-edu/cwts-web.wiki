This document describes common tasks of content editing.

## News and Carousel (slideshow)

News and Carousel are shown in the homepage widget. To add a item in News or Carousel, please prepare

1. An poster image
2. The URL for users to visit
3. Title and contents under the News item

### Image preparation

Put the image in `assets-original/news` or `assets-original/carousel` and follow [the instruction](https://github.com/cwts-edu/cwts-web/tree/master/assets-original) to generate the corresponding images in `public/images/news` or `public/images/carousel`. The tool generates the images with right size, format and compression. It is better to do it manually.

If the tool's cropping doesn't look good, please crop the image manually into a roughly similar aspect ratio. Then run the tool to regenerate the images.

### Change News

News contents are located in [`src/content/news`](https://github.com/cwts-edu/cwts-web/tree/master/src/content/news).

* Name the file with `[date]-[title].md`.
*  All fields in the frontmatters are required.
   * `title` is shown under the image
   * `date` is used to sort the news items from latest to oldest. Only recent 4 items are shown
   * `thumbnail` is the URL path of the image. Remove `public` prefix from the file path should work. E.g. if the image path is `public/images/news/lectureship-400x220.jpg` then set the `thumbnail` to `/images/news/lectureship-400x220.jpg`.
   * `url` is the URL user will click and visit. Remove `https://www.cwts.edu` from the URL helps it work both in development and in production website. E.g. if the URL is `https://www.cwts.edu/zh/news-events/tan-lectureship/` set the `url` to `/zh/news-events/tan-lectureship/`.
* The content after the frontmatters is shown with smaller font under the News title. Use [markdown paragraph](https://www.markdownguide.org/basic-syntax/#paragraphs-1) to make new line in the content.

Only latest 4 News items can be shown. Older ones can be deleted. Remember to delete the related images.

### Change Carousel (slideshow)

The Carousel can be edited with [`src/content/homepage/carousel.yml`](https://github.com/cwts-edu/cwts-web/blob/master/src/content/homepage/carousel.yml).

The file is in YAML format. The whole file is a list of items with 2 fields: `link` and `image`. The top ones are first to show in the Carousel.

* Add a new item in the appropriate location in the list
* Set the `image` field to the URL of the image. Remove `public` prefix from the file path should work. E.g. if the image path is `public/images/carousel/lectureship-banner.jpg` then set the `thumbnail` to `/images/carousel/lectureship-banner.jpg`.
* Set the `link` field to the URL that users will click and visit. Remove `https://www.cwts.edu` from the URL helps it work both in development and in production website. E.g. if the URL is `https://www.cwts.edu/zh/news-events/tan-lectureship/` set the `url` to `/zh/news-events/tan-lectureship/`.

The Carousel can show many items. But it is still recommended to remove out-of-date items to reduce the homepage download size. Remember to remove the images while removing the Carousel item.


## Update Assembly (早會) page

Assembly (早會) page shows upcoming topics of Assembly as well as links to past event recordings. The page is generated from [`/src/content/pages/zh/student-life/assembly.mdx`](https://github.com/cwts-edu/cwts-web/blob/master/src/content/pages/zh/student-life/assembly.mdx).

The page is a MDX page, a Markdown page with the ability to add custom tags. We use this syntax to import tables in CSV format into the page:

```xml
<CsvTable csv={csvData("assembly/upcoming")} />

<CsvTable csv={csvData("assembly/2023-H1")} />
```

The string inside `csvData` refers to the CSV files inside [`/src/content/csv/assembly`](https://github.com/cwts-edu/cwts-web/tree/master/src/content/csv/assembly).

Read the [README file](https://github.com/cwts-edu/cwts-web/tree/master/src/content/csv/assembly/README) to understand how the CSV is transformed into a HTML table.

---

### Syncing Data (Recommended Automated Way)

Instead of manually downloading and renaming files, you can use the built-in synchronization tool:

1. **Edit the Spreadsheet**: Open [the Google Sheet file](https://docs.google.com/spreadsheets/d/1pMvDonk-NKsC9Ajvf651PXT50o9Z5prlQhMGcMXkLow/edit) and make your changes.
2. **Run the Sync Command**: In your terminal, run:
   ```bash
   npm run sync-assembly
   ```
3. **Commit Changes**: The script will automatically update all CSV files in `/src/content/csv/assembly/`. Simply commit these changes to GitHub to trigger the site deployment.

> [!NOTE]
> The script automatically removes redundant quotes and empty trailing rows/columns, ensuring the codebase stays clean.

---

### New semester

Every semester a new CSV file should be created under [`/src/content/csv/assembly`](https://github.com/cwts-edu/cwts-web/tree/master/src/content/csv/assembly). And edit the file [`/src/content/pages/zh/student-life/assembly.mdx`](https://github.com/cwts-edu/cwts-web/blob/master/src/content/pages/zh/student-life/assembly.mdx) to insert the new table to the page.

1. **Name the file**: Use the format `[year]-H[1,2].csv`. For example, for the 2nd half of 2023, the file should be `2023-H2.csv`.
2. **Setup in Google Sheets**: Create or ensure there is a sheet named exactly after the file (e.g., `2023-H2`).
3. **Sync**: Run the sync command mentioned above to pull the new sheet into the project.

---

### Manual Backup (If automation is unavailable)

If you cannot run the sync command, you can still update files manually:

1. Edit [the Google Sheet file](https://docs.google.com/spreadsheets/d/1pMvDonk-NKsC9Ajvf651PXT50o9Z5prlQhMGcMXkLow/edit).
2. Download the sheet via menu `File -> Download -> Comma Separated Values (.csv)`.
3. Use the downloaded file to replace the corresponding file under [`/src/content/csv/assembly`](https://github.com/cwts-edu/cwts-web/tree/master/src/content/csv/assembly).
4. **Important**: Ensure the filename matches (e.g., `upcoming.csv` or `2023-H2.csv`).

### CSV Format Requirements

The first row of the sheet should be the table header. The header and rows are transformed into a HTML table literally except columns named with `.video` suffix. The column with such suffix will become a link with video icon. The linked URL is the cell content in the CSV.

| 日期       | 講員     | 主題             | 視頻/錄音.video                              | 視頻/錄音  |
|----------|--------|----------------|------------------------------------------|--------|
| 03/03/21 | 羅中華 師母 | 宣教士關懷 – 關懷的金字塔 |                                          | （版權内容） |
| 02/24/21 | 羅一強 牧師 | 成為主的精兵         | https://player.vimeo.com/video/516512224 |        |

Both column `視頻/錄音.video` and `視頻/錄音` will create `視頻/錄音` column in HTML table. Most rows should fill `視頻/錄音.video` column with a Vimeo link.
 

## Job Posting

New jobs can be added to [`/src/content/jobs`](https://github.com/cwts-edu/cwts-web/tree/master/src/content/jobs) directory.

*  Name the file with posting date. If there are multiple posting in a single date, name them with `[date]-[number].md`.
*  In the frontmatters, 3 fields are required
   * `title` is title of course 
   * `location` can be "City, State", e.g. "San Jose, CA", or any other location like "Shanghai, China"
   * `date` is the job posting date. The postings are sorted by the date. The latest ones are on the top of the list.
*  Then you can choose to set an addition field `file` to link the job posting to a PDF file. See below how to upload a PDF file.
*  If `file` field is not set, the Markdown content after the frontmatters are shown when users click the job posting.

We show job postings within one year from current date of website build date. But the job posting files are not deleted automatically. Please delete old posts that are more than 1 year old. Remember to delete the PDF files as well.

### Upload job posting PDF

Add your job posting to [`/public/docs/jobs`](https://github.com/cwts-edu/cwts-web/tree/master/public/docs/jobs) directory. Adding a date before the file name is recommended to make it easy to find the corresponding files when deleting the postings. Remove `public` prefix from the file path to set the `file` field. E.g. if the PDF file path is `/public/docs/jobs/2023-03-20-Cantonese-Pastor-RespQua.pdf`, set the `file` field to `/docs/jobs/2023-03-20-Cantonese-Pastor-RespQua.pdf`.


## Newsletter

### Setup for the first time

In order to run the `process-pdfs` script, 2 command line tools, `pdfinfo` and `pdftoppm` should be installed. Both poppler and Xpdf provides these tools. But we only support poppler. Here is how to install the tools:

1. Download the latest binary release from [poppler windows release](https://github.com/oschwartz10612/poppler-windows/releases). For example: [Release-24.08.0-0.zip](https://github.com/oschwartz10612/poppler-windows/releases/download/v24.08.0-0/Release-24.08.0-0.zip)
2. Extract the zip file somewhere.
3. Go into the extracted folder, find `poppler-version > Library > bin` folder.
4. Find a permanent location to put your tools. For example, `C:\poppler`. Copy all the files in `bin` folder into the folder you choose.
5. Follow [the instruction to add the folder](https://www.architectryan.com/2018/03/17/add-to-the-path-on-windows-10/ ), `C:\poppler` in the example, to PATH environment variable.
6. Open a terminal. Try to run `pdfinfo -v` and `pdftoppm -v` in your terminal to verify if the tool is successfully installed.

### Add a new newsletter

Newsletters are automatically populated from the list of files. The files are located in [`/public/docs/newsletter`](https://github.com/cwts-edu/cwts-web/tree/master/public/docs/newsletter). To publish a new issue, follow these steps:

1. Copy the new PDF file into [`/public/docs/newsletter`](https://github.com/cwts-edu/cwts-web/tree/master/public/docs/newsletter) folder.
2. Rename the file in the format newsletter-[year][issue]. Issue can be A, B, C or D, representing the 4 issues in each quarter. E.g. for 2023 third issue, name the file `newsletter-2023C.pdf`
3. In the root of the project, run

   ```sh
   npm run process-pdfs
   ```

   to generate a cover image for each PDF file.
4. The newsletter page should automatically list the new issue. Follow the rest of workflow to commit the changes to the website.


## Pages

Add `.md` or `.mdx` files in `src/content/pages` will add new pages in the website. It is the most basic format of content pages. Once a page is added, the website will automatically create:

* The HTML file in corresponding directory
* A link to the new page in the parent directory listing page
* Listing of subdirectory (if there is any) below the content of the page
* Breadcrumb links (links to the parent and ancestor pages)

The link in the site menu system may not be automatically populated. See [Menu](#menu) section to see if the page can be automatically added to the menu.

To create a new page, these information are needed:

### File name

Pick a place to put the new page. First pick the language, `zh` for Chinese or `en` for English. Then, pick a section. Choose from the 2 options below:

1. Create a `.md` or `.mdx` file under the section you want to put
2. Create a new directory, and add an `index.md` or `index.mdx` inside the directory

Both will create the same outputs. But the second option makes it possible to add more sub-pages inside the new directory. If you are not sure, just choose option 1. Convert it into directory when needed.

### Frontmatters

The frontmatter of the page should look like

```yaml
---
title: 信仰告白
order: 101
coverImage: "/images/covers/about/statement-of-faith.cover.jpg"
thumbnail: "/images/covers/about/statement-of-faith.thumbnail.jpg"
---
```

### Order

The order is a number (could be a decimal). Pages in a same language are sorted globally. So we have a convention for the order number.

The order number is a decimal number. The whole part represents the order of section and the first level of pages below the section level. The hundred digit is the section, and the ones and tens are page number (we need 2 digits in case there are more than 10 pages in a section). The page number 0 is for the section listing page (`index.md`). The fractional part is optional. If there are sub-pages, each level of sub-pages takes one digit in the fractional part.

For example, `order: 201` means this page is the 1st page in the 2nd section. `order: 203.4` means this page is the 4th sub-page in the 3rd page of 2nd section. `order: 400` is the index page of 4th section.

### Images

`coverImage` refers to the background image under page title.

![cover image example](https://i.imgur.com/In03SRK.png)

`thumbnail` refers to the image in the parent directory listing page

![thumbnail image example](https://i.imgur.com/u46yljw.png)

Both images can be generated with the `process-images` tool. Put the original high-res image in `assets-original/covers` and follow the similar instruction in [image preparation section](#image-preparation). The tool will generate the images in the right size and brightness inside `public/images/covers/`. The same directory structure will be replicated from `assets-original/covers/` to `public/images/covers/`.

### Page content

The page content can be written in Markdown or HTML.

A table of links to sub-pages is automatically added right after the page content. To avoid this behavior, set `showChildren: false` in the page frontmatter.


## Menu

Menu items are defined in `src/content/menu/en.yml` and `src/content/menu/zh.yml`. An item can be specified in 2 ways.

Page-based menu item:

```yaml
page: path/to/the/page
includeChildren: true
noUrl: true
```

The value of `page` field is the path under `src/content/pages` without file extension name. The page title is used as the menu item name, and the page URL is the target of the menu link. Website building script will fail if a menu item refers to an non-existing page. So it is preferred way to link to internal pages to avoid typo.

`includeChildren: true` can be set to add children of the page as sub-menu items.

`noUrl: true` makes the link not clickable. For section level menu with children, we should always set it. Otherwise, touch device will not be able to open the menu without clicking the link.

The second way is setting the menu item name and URL directly:

```yaml
name: Menu Item Name
url: /path/to/the/url
```

The `url` can be anything, even to external sites. If `url` is missing, the menu item is not clickable.

`children:` field specifies the sub-menu items manually. For page-based menu, `includeChildren: true` is preferred. The UI component, namely `src/components/header/MobileNavbar.astro` and `src/components/header/Navbar.astro`, will choose the right style to render the children. Currently we render up to 3 levels of menu items.
