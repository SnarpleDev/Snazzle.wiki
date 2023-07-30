Hosting a public Snazzle instance is quite easy, but there are steps involved, so let's go through those.

# Replit (recommended for public servers)
If you're hosting it on Replit just fork [this repl](https://snazzle-repl.redstonescratch.repl.co/). 
It's a version of Snazzle modified specifically to run on Replit.

Just please take note that there are a few limitations involved with Replit and the Scratch API.

If there are any bugs, [create an issue](https://github.com/redstone-scratch/Snazzle/issues) and tag it with `replit`.
We'll get to you as soon as possible.

If you're on Replit, you're done! You can leave now.
<!--
# Elsewhere
...but if you're not on Replit, it's a lot more complicated than that.

## Requirements
- Python 3.8 or above

- A server on hand that you can install it on (although replit will work)

## Clone the Repo

First, clone the repo and open it in your favourite code editor. 

If you don't have one, Notepad will work fine, but I recommend either [Notepad++](https://notepad-plus-plus.org/) or [VS Code](https://code.visualstudio.com/).

## Scratch Auth
Next, you're going to want to enable Scratch Auth. 

The following steps all take place on [Supabase](https://supabase.com):
1. Create a Supabase account
2. Create a project
3. Create a database with the columns "username" and "satoken".

Now return to your code editor and create a `.env` file that looks like this:
```.env
USE_SUPABASE="yes"
SUPABASE_KEY="<insert API key>"
```
To disable Supabase at any time, change `USE_SUPABASE` to `"no"`.

Finally, go to `main.py` and change `host` and `port` on line 356, or under wherever it says this:
```python3
# CHANGE THIS IF YOU'RE RUNNING A PUBLIC SERVER
```

And you're done! Now you can fiddle around with your new public server and question why you didn't just use Replit.
-->