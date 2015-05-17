What kinds of issues did you run into here?

Here's a script that rather crudely gets the job done

```groovy
// just do all possible arrangements of these names, from
// "Billy" all the way out to "Ricky Ricky Ricky Ricky Ricky Ricky"
def firstNames = ['Billy','Bobby','Joe','Timmy','Tommy','Ricky']
def lst = firstNames.clone()
(1..5).each { lst += GroovyCollections.combinations([firstNames,lst]) }
def strings = lst.collect { it instanceof String ? it : it.flatten().join(' ') }
println strings.sort().unique().join ('\n')
```
You could have done all the work of writing the file in a Groovy class.  But that seems like work.

```bash
~/workspace/qats-random$ groovy CombineFirsts.groovy  > first_names.txt
```

So, using this formation we have 
```
~/workspace/qats-random$ wc -l first_names.txt 
   55986 first_names.txt
```

55986 names.


As for the second part...
To actually fill a 256-char database column, you'd probably have to add more names to the initial list of 6.  Why might that be?

To restrict the initial list of names to the original 6 and still fill a 256-char column, we get into the business of including names like "Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Bob."

Although we have a small set of initial data, the resulting number of names is HUGE and has the potential to take a LONG time to create.  The longest names we could formulate would be something like

>Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy Billy

Unless you do something clever like [memoize](http://en.wikipedia.org/wiki/Memoization) the calculations, you might wind up creating an algorithm that won't finish before the end of your lifetime.  Even then, who knows.

For an x-word combination of the above 6 names, we have

![summation](http://www4c.wolframalpha.com/Calculate/MSP/MSP421g7f8h6e543037bg00003e60e890h44fei4g?MSPStoreType=image/gif&s=63&w=122.&h=46.)

The important part here is that the growth is not linear.  

* 1-word combo: 6^1 = 6
* 2-word combo: 6^2 + 6^1 = 42 
* 3-word combo: 6^3 + 6^2 + 6^1 = 258
* 4-word combo: 6^4 + 6^3 + 6^2 + 6^1 = 1554
* ...
* 6-word combo: 55986
* ...
* 42-word combo: 5.77475764078049e+32

The moral of the story here is that these things grow rapidly, and if you tried to actually get all (6/5) * (6^42 - 1) combinations assembled, you're likely still waiting for them.
