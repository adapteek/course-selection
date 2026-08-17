# lu4042-ap-ucrs# Simple FastAPI Project

یک پروژه ساده آموزشی با FastAPI.

## امکانات

- ایجاد دانشجو
- مشاهده لیست دانشجویان
- مشاهده یک دانشجو با id
- حذف دانشجو
- مستندات Swagger

## نصب و اجرا در Windows

```powershell
cd simple_fastapi_project
py -m venv venv
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt
py -m uvicorn main:app --reload
```

اگر از CMD استفاده می‌کنید:

```cmd
cd simple_fastapi_project
py -m venv venv
venv\Scripts\activate.bat
pip install -r requirements.txt
py -m uvicorn main:app --reload
```

## اجرای Swagger

بعد از اجرای پروژه، آدرس زیر را باز کنید:

```text
http://127.0.0.1:8000/docs
```

## نمونه درخواست ایجاد دانشجو

```json
{
  "first_name": "Ali",
  "last_name": "Ahmadi",
  "student_number": "40012345",
  "major": "Computer Engineering"
}
```