# TODO list / notes
1. Ask how they actually want to use everything
   3. blood suger @ triage?
   4. some people just come to triage to get measure
	   1. API have a next_station input param?
   5. how to deal with super old paper record?
   7. What have failed
	   1. network (router, wifi on computer, etc)
	   2. fingerprint
		   1. software
		   2. connection of hardware
		   3. etc?
	   4. "Data transfer" -- in one of the documtation (blog type thing)
		   1. what does it even mean???
	   2. kids messing with the gadgets
	   	   3. esp w/ cables
	   3. difficult in training
		   4. a) why they need training
		   5. b) no people to do it
		   6. c) the software is not intuitive in the first place?
	   7. a lot of slow typer
		   8. how can we minimize the need of typing
	   9. sudden restart of the system
		   10. sol. 1) handle it
		   11. sol. 2) no need to restart under any circumstances
			   12. e.g. water proof everything
2. Before final deliverary, use cache library to increase API performance
   1. be careful about the logic (data integrity)
4. check [node pg native](https://github.com/brianc/node-pg-native)
   1. increase performance?
5. Some of last year's implamentation
	6. Reports in xlsx
	7. password requirement
		8. at least 1 digit
		9. at least 1 letter
	10. admin panel
		11. nothing gets updated until the update button is pressed. 
14. Scan everything
	17. passport
19. Synchronisation  
    1. The logic behind syncronization  
        1. Check if pg is running
            1. if not, ERROR
        2. Check if database "sight" exists
            1. if not, skip to step 6
        3. Check if schema "vX" exists
            1. if not, skip to step 6
        4. Check if there is anything left in the `to_be_sync` table
            1. if yes, push each of them to heroku (`POST /vX/sync/`)
        5. destroy the db "sight"
        6. [`pg:pull`](https://devcenter.heroku.com/articles/heroku-postgresql#pg-push-and-pg-pull) the whole thing  
            `PGUSER=????? PGPASSWORD=??????? heroku pg:pull HEROKU_POSTGRESQL_MEGENTA sight --app ehr-api`
    2. System requirement
        - Raspberry Pi 2 (ARMv7)
        - `heroku-cli` installed and log-in  
            `wget -O- https://toolbelt.heroku.com/install-ubuntu.sh | sh`
        - `postgresql` installed