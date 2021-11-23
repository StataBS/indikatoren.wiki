**Problem:** Wenn auf der x-Achse Jahreskombinationen in der Form 2000/01 bis 2011/12 angezeigt werden sollen, dann interpretieren Edge/Chrome das als Monate und geben 2000-01 bzw. 2011-12 aus. 

**Lösung:**


	  "xAxis": {
		"labels": {
		  formatter: function () {
			return this.value.replace('-', '/'); //workaround for Chrome which automatically replaces e.g. 2000/01 by 2000-01 (interprets it as year/month)
		  }
		}
	  },


Bsp: 8348, 8451