Hello! Welcome to the SEALO Wiki, this page is all about the /cogs/dict.py file.


You can use this in any of your projects, just add it to any directory, in this example I'll use cogs.

In your main file that you will need the definition in, you need to import dict.py like this:

`from cogs.dict import define`

Define is the class inside of the module.

If you don't want the welcome message it shows when you import it, go into dict.py and place a # before
`print("\nNevexo's Wikipedia and Urban Dictionary API Tool\nV:x.x")`
So it looks like:
`#print("\nNevexo's Wikipedia and Urban Dictionary API Tool\nV:x.x")`

Now, if you get an error, you need to
`pip3 install wikipedia`
I'll change the way the wikipedia api works soon.

Okay, let's call it.
Urban Dictionary first:
This code will just print the definition into the console, but it's just a string, do with it what ever you want.
`print(define.urban('definition'))`
Will print into console:
`Urban's _top_ result`

But sometimes your user will search for something that urban doesn't know about, in which case do this:
`definition = define.urban("query")
if definition != False:
  print(definition)
else:
  print("Sorry, Urban Dicitionary didn't return a definition for this word, maybe it doesn't exist?
`

This will tell the user if that query doesn't exist.

More technical details:

Reponses from cogs.dict.py:
`'False' = server error, or the lookup failed`
`string = _top_ definition of the query on Urban Dictionary.

# Wikipedia

The Wikipedia part of the module isn't finished, it even uses a module, I suggest removing it from cogs.dict when you add it for Urban. But just incase you want to use it, here's how.

`pip3 install Wikipedia`
To get the module it requires

`defin = define.wiki(query)
if defin != False:
  print(defin)
else:
  print("Error, couldn't find the page you requested`

It's basically the same response as Urban.