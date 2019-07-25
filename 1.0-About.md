# What is Barcode Buddy

Barcode Buddy is a program that connects to [Grocy](https://github.com/grocy/grocy). It makes using a barcode scanner a lot easier - ideally the barcode scanner is connected to the server / computer where Barcode Buddy is running on and grabs its input. Alternatively the barcodes can be manually added with the web ui.

The barcode is then processed: If Grocy already knows the barcode, the stock will be adjusted accordingly. Otherwise Barcode Buddy will try to look up the product. If the lookup succeeded, the correct Grocy product will be preselected, provided that a product with a similar name was added before and the user selected a tag.

If the product could not be looked up, the user can select it manually.