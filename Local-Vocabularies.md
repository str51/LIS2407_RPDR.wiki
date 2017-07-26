## Eleganza Extravaganza!: Developing Local Vocabularies for RuPaul's Drag Race. 

We will continue to develop local vocabularies to enrich metadata about objects in the RuPaul's Drag Race collection. Each specialized vocabulary is described below with examples. 

### Queen Name/Given Name

Many drag queens perform under stage names which often have bawdy or comedic subtexts. The queen known as Mimi Imfurst, for example, competed on Season 3 of Drag Race and actor Steven Polito has been performing as Hedda Lettuce since the early 1990s. Aside from [RuPaul](https://lccn.loc.gov/n93091845) and a handful of other famous drag queens ([Lady Bunny](https://lccn.loc.gov/no2010041590), [Divine](https://lccn.loc.gov/n88600210), etc.), LC currently has few name authority files for drag queens stage names or given names. Since some queens go by shortened or altered versions of their stage names, or are publicly known by both their stage name and given name, these items could easily be entered inconsistently. 

For that reason, we are creating a list of authoritative drag queen names and given names for these specialized fields in our metadata. Since the Queen Names are often stage names, they are not listed last name first; instead, they are listed in the way that they are commonly used in Drag Race (and the way in which our users will likely search). This also allows optimal representation of perforing names that are puns or phrases, as well as performers like Drag Race Season 8 winner "Bob The Drag Queen," whose have names that cannot be represented as Last Name, First Name. For instance, the queen below is **Alyssa Edwards** in our queen name vocabulary. 

![Alyssa Edwards](http://media.tumblr.com/b5f627aa37d00426cc104f7da18f1fee/tumblr_inline_mr0rvtQuF11qz4rgp.gif)

But the same performer is listed as **Johnson, Justin, 1980-** in our given name vocabulary. 

![Justin Johnson](http://blog.chron.com/tubular/wp-content/blogs.dir/1943/files/texas-rupauls-drag-race-star-alyssa-edwards/tumblr_mojdh2oay81qf73hco1_500.gif)

Some performers, such as Chad Michaels, do not use a different name when they perform. In these cases, their names are still both represented in both lists. So this is **Chad Michaels** the drag queen...

![Chad Michaels in drag](https://media.giphy.com/media/6sM8FyCgecOSA/giphy.gif)

...and this is **Michaels, Chad (performer)**.

![Chad Michaels out of drag](https://media.giphy.com/media/TTOKW1KbIIq2s/giphy.gif)

The queen name and given name are linked in our metadata, as well. 

### Drag Terms

While LCSH terms are useful, many distinct concepts in gay lingo or drag culture are difficult to represent only using terms from LC Authorities. For instance, the closest LCSH term to "Drag Queen" is "Female Impersonator," even though "Drag Shows" is an authorized LC term. Additionally, terms like "reading," which refers to the practice of lobbing good natured and humorous - but often true - insults at another person or drag queen, are hard to represent through LC Authorities in ways that will be easily-understood by our target audience. The closest item in LC Authorities we could find to "reading" was "Invective." While "Invective" may technically represent "reading," it is unlikely to be useful for patrons familiar with drag lingo. Therefore, we are keeping a list of drag terms along with a corresponding LC subject term for our metadata. The LC terms will be incorporated into <mods:topic> while the corresponding Drag Race-specific terms will be included in <rpdr:rpdrSubject>. 

![](https://media.giphy.com/media/4jcLV8If0NYTC/giphy.gif)

_Above: Bianca Del Rio, winner of RPDR Season 6, reads a fellow competitor_

### RPDR Season

While RPDR season could be included in several ways in our MODS-based schema, there is ample possibility for inconsistencies. Some items, such as performances or writing by Drag Race participants that occurred before or after Drag Race, might not otherwise be described using the performer's Drag Race season. In all cases, though, researchers and fans will benefit from limiting or refining searches based on events or queens who participated in a specific season. This item is structured with a descriptor ("Season" or "All-Stars") followed by a numeral indicating the season number. 