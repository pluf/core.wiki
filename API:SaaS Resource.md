# منابع


## فهرست

	/resource/find
	Method : GET
	
کلید‌های فیلتر

- mime_type

کلیدهای جستجو

- file
- description
- mime_type

کلیدهای مرتب سازی

- mime_type
- creation_dtime
- modif_dtime

## اضافه کردن 

تنها مالک می‌تواند این کار را انجام دهد.

فراخوانی زیر برای ایجاد یک منبع جدید در نظر گرفته شده است.

	/resource/create
	Method : POST

پارامترهای ساخت:

- file : پرونده مورد نظر
- description : توضیحات
	
## گرفتن

	/resource/{resource id}
	method: GET

## حذف کردن

تنها مالک می‌تواند این کار را انجام دهد.

	/resource/{resource id}
	method: DELETE

## دانلود کردن

	/resource/{resource id}/download
	method: GET
