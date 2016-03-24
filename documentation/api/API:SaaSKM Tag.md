# تگ

تگ یک برچسب است که مقداری دلخاه می‌تواند داشته باشد. 

کاربرد تگ وسیع‌تر از برچسب است و می‌تواند ساختارهای دسته بندی را داشته باشد.


## جستجو

فراخوانی زیر برای جستجوی تگ‌ها به کار گرفته می‌شود.

	/tag/find
	method: GET

نتیجه این فراخوانی نیز به صورت لیست‌های صفحه بندی شده تولید می‌شود.

## ایجاد

فراخوانی زیر برای ایجاد یک برچسب جدید در سیستم در نظر گرفته شده است.

	/tag/create
	method: POST

پارامترهای این فراخواین عبارتند از:

- tag_key
- tag_value
- tag_title
- tag_description

موارد اول و دوم اجباری است.

## ایجاد دسته‌ای

در ایجاد دسته‌ای اطلاعات تمام برچسب‌ها به صورت یک پرونده دریافت شده و به صورت یکجا در پایگاه داده ذخیره می‌شود. فراخوانی زیر برای ایجاد دسته‌ای برچسب‌ها استفاده می‌شود:

	/tag/bulkyCreate
	method: POST

تنها ساختار مورد حمایت در این مدل JSON است.

نمونه‌ای از فایل ورودی:

	[
		{"tag_key":"k1","tag_value":"v1", "tag_title":"Tag title", "tag_description":"description"},
		{"tag_key":"k1","tag_value":"v2", "tag_title":"Tag title", "tag_description":"description"},
		{"tag_key":"k2","tag_value":"v1", "tag_title":"Tag title", "tag_description":"description"},
		{"tag_key":"k2","tag_value":"v2", "tag_title":"Tag title", "tag_description":"description"}
	]

## گرفتن

خصوصیت‌های یک تگ با استفاده از فراخوانی زیر قابل دسترسی است.

	/tag/{id}
	method: GET

در صورتی که شناسه در دسترس نباشد می‌تواند با فراخوانی زیر به برچسب دسترسی داشت:

	/tag
	method: GET

پارامتر این فراخوانی:

- tag_key
- tag_value


## حذف

فراخوانی زیر برای حذف یک تگ در نظر گرفته شده است.

	/tag/{id}
	method: DELETE