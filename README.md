# Student Card System

ระบบจัดการบัตรนักศึกษา - มหาวิทยาลัยราชภัฏนครปฐม

## โครงสร้างโปรเจค

```
student_card_system/
├── src/
│   ├── __init__.py
│   ├── models/
│   │   ├── __init__.py
│   │   ├── student.py
│   │   └── student_card.py
│   ├── services/
│   │   ├── __init__.py
│   │   ├── card_service.py
│   │   └── card_validator.py
│   ├── views/
│   │   ├── __init__.py
│   │   └── card_renderer.py
│   └── utils/
│       ├── __init__.py
│       └── thai_date.py
├── tests/
│   ├── __init__.py
│   ├── test_student.py
│   ├── test_student_card.py
│   └── test_card_service.py
├── assets/
│   ├── logo.png
│   └── photos/
├── main.py
├── requirements.txt
├── pyproject.toml
├── Dockerfile
└── README.md
```

## การติดตั้ง

```bash
pip install -r requirements.txt
```

## การรันโปรเจค

```bash
python main.py
```

## การรัน tests

```bash
pytest tests/ -v
```

## การรัน tests พร้อม coverage

```bash
pytest tests/ --cov=src --cov-report=html
```

## หลักการ OOP ที่ใช้

1. **Encapsulation** - ซ่อนข้อมูลด้วย private attributes (`_cards`)
2. **Abstraction** - แยกชั้น Model, Service, View
3. **Inheritance** - สามารถ extend class เพิ่มเติมได้
4. **Polymorphism** - ใช้ interface สำหรับ renderer ต่างๆ
5. **Composition** - StudentCard มี Student เป็นส่วนประกอบ
6. **Dataclass** - ใช้ Python dataclass สำหรับ model
7. **Type Hints** - ใช้ type hints สำหรับ code clarity
