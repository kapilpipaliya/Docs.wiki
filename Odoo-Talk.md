12:22 PM <Yakulu> purple So if you have performance problems, it may also come from custom codes (no indexes, joins etc)
12:23 PM you may have a look to : https://www.odoo.com/fr_FR/slides/slide/how-to-optimize-the-performance-229
12:23 PM or : https://www.odoo.com/fr_FR/slides/slide/orm-performance-optimizations-best-practices-506
12:23 PM <foo> Yakulu: thank you!
12:24 PM Yakulu: when did you first start using odoo?
12:24 PM <Roelt> Roel Adriaans foo, also make sure to read https://www.odoo.com/documentation/11.0/setup/deploy.html ..
12:24 PM <Yakulu> purple I guess I begin to work with in 2015, and offer it to customers since 2016
12:24 PM <foo> :) Just set up workers, 3 workers for 15 people should be ok... we'll see how it goes tomorrow.
12:24 PM <Roelt> Roel Adriaans foo, odoo with multple workers, pro<...> That :)
12:24 PM <foo> Roelt: yes, thank you! Yakulu shared that thankfully, setting up workers is good
12:25 PM Roelt: 3 workers, aws with 1 proc. I think that should be good for now, but now that I think about it we might have end users from time to time... we'll see
12:25 PM <Roelt> Roel Adriaans foo, indeed.. Also limit your cron workers, by default it's 2, and that's useless
12:25 PM <foo> Roelt: 800MB database SQL file that I loaded in, I wonder how that'll play
12:25 PM Yakulu: nice!
journalctl -u <your odoo service> -f
