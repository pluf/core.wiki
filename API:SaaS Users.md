# مدیریت اعضا

یک نرم افزار کاربری می‌توان عضویت‌هایی به شکل زیر داشته باشد:

- owner
- member
- authorized
- anonymous

# مالک‌ها

## گرفتن مالک‌ها

	/owner/find
	Method : GET

## اضافه کردن مالک

	/owner/{user id}
	Method : POST

## حذف مالک

	/owner/{user id}
	Method : DELETE

# اعضا

## فهرست عضو‌ها

	/member/find
	Method : GET

## اضافه کردن عضو

	/member/{user id}
	Method : POST

## حذف یک عضو

	/member/{user id}
	Method : DELETE

# معتبرها

## فهرست معتبرها

	/authorized/find
	Method : GET

## اضافه کردن فرد معتبر

	/authorized/{user id}
	Method : POST

## حذف معتبر

	/authorized/{user id}
	Method : DELETE
