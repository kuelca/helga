
```progressbar
    name: Reputation
    value: 60
    min: 1
    max: 100
    width: 300px
```


reputation obtained:
	 - order comleted ==🟢correctly==
	 - hidden quest complete
	 - 
	 

reputation lost:
	- order not completed
	- order comleted ==🔴incorrectly==
	- customer poisoned 
	


## reputation levels: start = 60

#### level 0 (0): game over

	3 days of suffering
	
#### level 1 (1-10): 10
	5 friends
	3-4 a day
	
	max base rep/day: 32
	min: 2 days (start = 60)
	(1 upg)
#### level 2 (10-25): 15
	+ 3
	5-6 a day

	max base rep/day: 48
	day 3: 124 -> 172
	day 4: 172 -> 220
	day 5: 220 -> 268
	min: 3 days

#### level 3 (25-45): 20
	+ 5
	5-7 a day

	max base rep/day: 56
	day 6: 268 -> 324
	day 7: 324 -> 380
	day 8: 380 -> 436
	day 9: 436 -> 492
	min: 4 days

	открывется возможность отравить (есть шанс получить некачественную рыбу)

#### level 4 (45-65): 20
	+6
	6-8 a day

	max base rep/day: 56
	day 6: 268 -> 324
	day 7: 324 -> 380
	day 8: 380 -> 436
	day 9: 436 -> 492
	min: 4 days

#### level 5 (65-95): 30
	 add working men: 6
	 +3 
	 6-8 + 2-4 WM a day (10 max)

	max base rep/day: 80
	day 13: 684 -> 764
	day 14: 764 -> 844
	day 15: 844 -> 924
	day 16: 924 -> 1000
	min: 4 days

#### level 6 (95+):
	+7
	12-14 a day
	max 35
	opt: 


1. все посетители которые были отравлены и больше не приходят снова начинают посещать заведение на 6 уровне (даже если после этого мы обратно теряем репутацию. т.е. 6 уровень обнуляет)
2. отравленные посетители переходят на 1/2 уровня выше т.к. теряют к тебе доверие
3. отравленные посетители переходят а 6 уровень пока ты не обслужишь их верно 3 раза, после чего они возвращаются на свой уровень


- некачественный ингредиент в ухе негативно влияет на репутацию каждый раз когда ты подаешь уху до конца для 


граф
х - уровни
у - кол-во репы

графики: 
сложность
кол-во квестов
