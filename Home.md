Welcome to the notion-super-tags wiki!

## Glossary
**supertag**<br>
Supertag is any internal Notion link that:
1. Starts with "_" underscore (e.g. _sales-and-marketing, _sales and marketing, _salesAndMarketing). And,
2. Is type "mention". And,
3. (Kind of) Lives in the SUPERTAGS Database.

GOTCHA: If you have a supertag which starts with "_" and of type mention, but declared outside of the SUPERTAGS Database, then we'll automatically move it to the SUPERTAGS Database on the next run (given that there're no blocks within that supertag).


**SUPERTAGS Database**<br>
SUPERTAGS Database is the place where all the supertags live. If a supertag is created anywhere in the workspace, we'll move them to SUPERTAGS Database during compilation.


**supertag homepage**<br>
Supertag homepage is the page (under SUPERTAGS Database) for each supertag. This is where all the blocks referencing the supertag are appended.<br>
Example: Let's say you've a supertag named _marketing-and-sales. You call the supertag in three different blocks: block_a, block_b, and block_c. Upon compilation, we'll append the content of all the blocks to the supertag homepage named _marketing-and-sales.



## Rules


## Guidelines

## User Flows

**What if a user deletes the supertag from the block after compilation (i.e. block has already been appended to the supertag homepage and then user deletes the supertag from the block)? What will happen after the next compilation?**<br>
Nothing. Once a block has been appended to the supertag homepage, we don't touch it. This is because, user could have re-structured the homepage by adding more elements or changing the ordering of the blocks. If user doesn't want the block in the supertag homepage, they have to manually clean it up.