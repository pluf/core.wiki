# بخش بندی برد الکترونیک

هر بردی شامل بخش‌های متفاوتی می‌شود.

به صورت پیش فرض برای هر برود یک بخش به نام main ایجاد می‌شود.

کارتها می‌توانند در بخش‌های متفاوت برد قرار گیرند.



## ایجاد بخش

	/section/create
	method: POST

## حذف بخش

	/section/{section id}
	method: DELETE

## گرفتن بخش‌ها

	/section/{section id}
	method: GET

## فهرست بخش‌ها

	/section/find
	method: GET