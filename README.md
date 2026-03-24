# Notes API - JWT Authentication Project

## 📋 Описание проекта

**Notes API** — простое REST API для создания заметок с JWT аутентификацией.

### Функциональность:
- ✅ Регистрация пользователей
- ✅ Login → получение Access + Refresh токенов
- ✅ CRUD заметок (только свои)
- ✅ JWT аутентификация
- ✅ Refresh token mechanism
- ✅ Logout (token invalidation)

### Endpoints:
```
POST   /api/auth/register     - Регистрация
POST   /api/auth/login        - Вход (получение токенов)
POST   /api/auth/refresh      - Обновление токенов
POST   /api/auth/logout       - Выход

GET    /api/notes             - Мои заметки
POST   /api/notes             - Создать заметку
GET    /api/notes/{id}        - Получить заметку
PUT    /api/notes/{id}        - Обновить заметку
DELETE /api/notes/{id}        - Удалить заметку
```

## 🚀 Запуск проекта

### Требования:
- Java 17+
- Maven 3.6+

### Шаги для запуска:

1. **Клонировать проект:**
```bash
git clone <repository-url>
cd NotesAPI
```

2. **Скомпилировать проект:**
```bash
./mvnw clean compile
```

3. **Запустить приложение:**
```bash
./mvnw spring-boot:run
```

Или через IDE:
- Откройте `NotesApiApplication.java`
- Нажмите Run

### Доступ к H2 Console:
http://localhost:8080/h2-console

**Настройки подключения:**
- JDBC URL: `jdbc:h2:mem:notesdb`
- User Name: `sa`
- Password: (пустой)

## 🧪 Тестирование в Postman

### 1. Регистрация пользователя
```
POST http://localhost:8080/api/auth/register
Content-Type: application/json

{
  "username": "john",
  "email": "john@example.com",
  "password": "password123"
}
```

### 2. Вход (получение токенов)
```
POST http://localhost:8080/api/auth/login
Content-Type: application/json

{
  "username": "john",
  "password": "password123"
}
```

**Ответ:**
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "tokenType": "Bearer",
  "expiresIn": 900000,
  "username": "john"
}
```

### 3. Создание заметки
```
POST http://localhost:8080/api/notes
Authorization: Bearer <access_token>
Content-Type: application/json

{
  "title": "My First Note",
  "content": "This is my first note using JWT!"
}
```

### 4. Получение всех заметок
```
GET http://localhost:8080/api/notes
Authorization: Bearer <access_token>
```

### 5. Обновление токенов
```
POST http://localhost:8080/api/auth/refresh
Content-Type: application/json

{
  "refreshToken": "<refresh_token>"
}
```

### 6. Выход
```
POST http://localhost:8080/api/auth/logout
Authorization: Bearer <access_token>
```

## 🔧 Структура проекта

```
src/main/java/com/example/notesapi/
├── config/
│   └── SecurityConfig.java
├── controller/
│   ├── AuthController.java
│   └── NoteController.java
├── dto/
│   ├── request/
│   │   ├── LoginRequest.java
│   │   ├── RegisterRequest.java
│   │   ├── RefreshTokenRequest.java
│   │   └── NoteRequest.java
│   └── response/
│       ├── JwtResponse.java
│       └── NoteResponse.java
├── entity/
│   ├── User.java
│   ├── Note.java
│   └── RefreshToken.java
├── repository/
│   ├── UserRepository.java
│   ├── NoteRepository.java
│   └── RefreshTokenRepository.java
├── security/
│   ├── JwtTokenProvider.java
│   ├── JwtAuthenticationFilter.java
│   └── CustomUserDetailsService.java
├── service/
│   ├── AuthService.java
│   └── NoteService.java
└── NotesApiApplication.java
```

## 🐛 Troubleshooting

### Проблема: Lombok не генерирует геттеры/сеттеры

**Решение 1:** Убедитесь что в IDE установлен Lombok plugin

**Решение 2:** Проверьте настройки annotation processor в IDE

**Решение 3:** Добавьте в pom.xml:
```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-compiler-plugin</artifactId>
    <version>3.11.0</version>
    <configuration>
        <source>17</source>
        <target>17</target>
        <annotationProcessorPaths>
            <path>
                <groupId>org.projectlombok</groupId>
                <artifactId>lombok</artifactId>
                <version>1.18.26</version>
            </path>
        </annotationProcessorPaths>
    </configuration>
</plugin>
```

### Проблема: 403 Forbidden на всех запросах

**Причина**: Токен не передаётся или невалиден

**Решение**:
1. Проверьте заголовок: `Authorization: Bearer <token>` 
2. Убедитесь что токен не истёк
3. Проверьте что `jwt.secret` одинаковый при генерации и валидации

## 🎓 Концепции которые освоили:

1. ✅ **JWT структура** (Header.Payload.Signature)
2. ✅ **Access vs Refresh токены**
3. ✅ **JWT генерация** (JwtTokenProvider)
4. ✅ **JWT валидация** (подпись + expiration)
5. ✅ **JWT фильтр** (на каждом запросе)
6. ✅ **Stateless authentication**
7. ✅ **Refresh Token Rotation**
8. ✅ **Token invalidation** (logout)
