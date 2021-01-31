# **Adding a gang | organization | job**


This short tutorial will enable you to add gangs, organizations and other jobs in general to esx_illegalWarehouses.
This tutorial is crucial because in order to rent a warehouse, the script will look in Config.lua to check if the job is defined in Config.Gangs.

***

## Adding a job

* Go to the root of the esx_illegalWarehouses folder and open **config.lua**
* Scroll to the bottom, you will see this array : 
``` lua
Config.Gangs = {
	ballas = {
		Name = "Ballas"
	},
	biker = {
		Name = "Bikers"
	},
	families = {
		Name = "Families"
	},
	mafia = {
		Name = "La Grande Table"
	},
	vagos = {
		Name = "Vagos"
	}
}
```

This array is composed of multiple arrays which are used by the script. The structure of each sub-array is as follows:
``` lua
	gangname= {
 		Name = "displayName"
	}
```

In order to add a new job to the script, you must add after the last sub-arrays right curly bracket a comma then paste under it a new sub-array without the comma at the end of it.

Then change : 
* **gangname** => set it to the jobname of the gang, org, job that you want. **/!\ It must be the same as the jobname defined in the table jobs inside your DB /!\**
* **Name** => set it as you please, just mind to keep the double quotation marks.

If I wanted to add for example the job called **banker** and call it **Cool bankers** the array would look like : 

``` lua
Config.Gangs = {
	ballas = {
		Name = "Ballas"
	},
	biker = {
		Name = "Bikers"
	},
	families = {
		Name = "Families"
	},
	mafia = {
		Name = "La Grande Table"
	},
	vagos = {
		Name = "Vagos"
	},
	banker = {
		Name = "Cool bankers"
	}
}
```

***

## Removing a job

Removing a job is quite simple, it must be the opposite of what you just did. For it to be practical, here is an example : 

### Before: 

``` lua
Config.Gangs = {
	ballas = {
		Name = "Ballas"
	},
	biker = {
		Name = "Bikers"
	},
	families = {
		Name = "Families"
	},
	mafia = {
		Name = "La Grande Table"
	},
	vagos = {
		Name = "Vagos"
	}
}
```

### After:
``` lua
Config.Gangs = {
	ballas = {
		Name = "Ballas"
	},
	biker = {
		Name = "Bikers"
	},
	families = {
		Name = "Families"
	},
	mafia = {
		Name = "La Grande Table"
	}
}
```
