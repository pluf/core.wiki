# لود کردن نقاط

یکی از راهکارهای پرکاربرد، لود کردن یک فهرست از نقاط در سیستم است. 

فراخوانی زیر برای این کار در نظر گرفته شده است:

	/location/load/gson
	method: POST

تمام پرونده‌هایی که به این درخواست اضافه شود بارگذاری خواهد شد.

ساختار پرونده‌هایی که به عنوان ورودی دریافت می‌شود:

	{
	  "version": 0.6,
	  "generator": "Overpass API",
	  "osm3s": {
	    "timestamp_osm_base": "2015-09-20T20:11:02Z",
	    "timestamp_areas_base": "2015-09-19T20:41:02Z",
	    "copyright": "The dat"
	  },
	  "elements": [
	    {
	      "type": "node",
	      "id": 25990999,
	      "lat": 35.7571391,
	      "lon": 51.4106377,
	      "tags": {
	        "amenity": "toilets"
	      }
	    }
	  ]
	}