# What and Why?

![White Space!](https://cf.geekdo-images.com/Gt1FzPn8nVwWYR0WvwxWCw__imagepagezoom/img/Pm1O38kAtB5bH4SFoC_aYAS2WKY=/fit-in/1200x900/filters:no_upscale():strip_icc()/pic7760170.jpg)

![Fixed](https://cf.geekdo-images.com/LcJzKXltOIEAYPvQl0ZYyg__imagepagezoom/img/HzZ0vs3g6q5RmNeLcig8dIrpFC4=/fit-in/1200x900/filters:no_upscale():strip_icc()/pic7760085.jpg)

Do you struggle with printing attractive books(rulebooks) from not so print-friendly PDF, dealing with white spaces between pages, or managing bleeding boxes around pages? These issues often lack easy solutions. I addressed them by building my own tool in Python few years ago. Now I rewrite it in NodeJS and share with others.

You can find the NPM page [https://www.npmjs.com/package/pdfbookhelper](https://www.npmjs.com/package/pdfbookhelper)



# What You Need

* NodeJS - Download it from https://nodejs.org/en/download.
  * I recommend selecting an LTS (Long Term Support) version. I tested it with v18, and it works well.

* Basic knowledge of working with files, folders, and using the command prompt (Windows) or Terminal (Mac, Linux).

# Procedure on using the CLI

1. Prepare Your Rulebook
* Start with the rulebook file in PDF format that you want to enhance.
* Rename it to something easy to type, like "input.pdf."
* Save it to a folder of your choice. If you're unsure, save it to your Home folder (e.g., c:\Users\[Username]\ on Windows or /home/[Username]/ on Mac/Linux).

2. Install NodeJS, Invoke the command prompt and Navigate to the Folder
* After installing NodeJS, open your command prompt (Windows) or Terminal (Mac, Linux).
* Navigate to the folder containing your PDF using the "cd" command. 
  * For example "cd c:\tmp" if you placed the file in c:\tmp. If your PDF is already in your home folder, you may already be there and skip this step.

3. Run the pdfbookhelper Command
* Type the following command and hit Enter:
```code
npx pdfbookhelper
```

Follow the on-screen instructions for additional details.

# Common Scenarios
**The following examples assume you have the input file "input.pdf" and want the output file to be "output.pdf". Free feel to substitute the value.**

## Scenario 1 - Remove White Spaces Between Pages and make it in bookbinding order.
Use this command to merge two pages into one, eliminating unnecessary white spaces between pages, especially useful when printing with duplex A3 printers:
```code
npx pdfbookhelper -m merge -i input.pdf -o output.pdf
```

Example:
* Input page: [A],[B],[C],[D],[E],[F],[G],[H]
* Output page: [HA],[BG],[FC],[DE]


## Scenario 2 - Trim Pages
To trim pages based on the trimBox data:
```code
npx pdfbookhelper -m chop -i input.pdf -o output.pdf -c trimBox
```
Example likes [https://boardgamegeek.com/filepage/196322/kanban-ev-official-rulebook](https://boardgamegeek.com/filepage/196322/kanban-ev-official-rulebook)

If your PDF has no trimBox data, you can provide your trimBox values.

Use the following command to obtain the mediaBox info, as your starting values.
```code
npx pdfbookhelper -m info -i input.pdf
```
Then compose and experiment your own trimBox value with the following command:
```code
npx pdfbookhelper -m chop -i input.pdf -o output.pdf -cx 10 -cy 10 -cw 100 -ch 100
```
Substitute the numbers after **cx** **cy** **cw** **ch** with your experiment values. 

The trim box is defined by a starting xy coordinates and its width and height. coordinate 0,0 is located at the left bottom. 

Repeat with different values until you are satisfy with the output.

## Scenario 3 - Divide a Page Evenly
Use this command to split a page evenly:
```code
npx pdfbookhelper -m half -i input.pdf -o output.pdf
```
Example:
* Input page: [AB],[CD]
* Output page: [A],[B],[C],[D]

Sometimes your input may look like this:
* Input page: [A],[BC],[DE],[F]

Example likes https://boardgamegeek.com/thread/3159162/english-rule-book

You can use the following arguments:
* Add -hsf to skip first page [A]
* Add -hsl to skip last page [F]