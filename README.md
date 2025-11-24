<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Регистрация и вход</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        
        body {
            background: linear-gradient(135deg, #6a11cb 0%, #2575fc 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }
        
        .container {
            background-color: white;
            border-radius: 10px;
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 450px;
            overflow: hidden;
        }
        
        .form-container {
            padding: 40px;
        }
        
        h1 {
            text-align: center;
            margin-bottom: 30px;
            color: #333;
        }
        
        .form-group {
            margin-bottom: 20px;
        }
        
        label {
            display: block;
            margin-bottom: 8px;
            font-weight: 500;
            color: #555;
        }
        
        input {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 16px;
            transition: border 0.3s;
        }
        
        input:focus {
            border-color: #6a11cb;
            outline: none;
        }
        
        button {
            width: 100%;
            padding: 12px;
            background: linear-gradient(135deg, #6a11cb 0%, #2575fc 100%);
            color: white;
            border: none;
            border-radius: 5px;
            font-size: 16px;
            font-weight: 600;
            cursor: pointer;
            transition: opacity 0.3s;
        }
        
        button:hover {
            opacity: 0.9;
        }
        
        .switch-form {
            text-align: center;
            margin-top: 20px;
            color: #666;
        }
        
        .switch-form a {
            color: #6a11cb;
            text-decoration: none;
            font-weight: 500;
            cursor: pointer;
        }
        
        .switch-form a:hover {
            text-decoration: underline;
        }
        
        .message {
            padding: 10px;
            margin-bottom: 20px;
            border-radius: 5px;
            text-align: center;
            display: none;
        }
        
        .success {
            background-color: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }
        
        .error {
            background-color: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }
        
        .hidden {
            display: none;
        }
        
        .user-info {
            padding: 40px;
            text-align: center;
        }
        
        .user-info h2 {
            margin-bottom: 20px;
            color: #333;
        }
        
        .user-info p {
            margin-bottom: 10px;
            color: #555;
        }
        
        .logout-btn {
            margin-top: 20px;
            background: #dc3545;
            width: auto;
            padding: 10px 20px;
        }
        
        @media (max-width: 480px) {
            .form-container {
                padding: 30px 20px;
            }
            
            .user-info {
                padding: 30px 20px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Форма входа -->
        <div id="login-form" class="form-container">
            <h1>Вход в систему</h1>
            <div id="login-message" class="message"></div>
            <form id="loginForm">
                <div class="form-group">
                    <label for="login-email">Email</label>
                    <input type="email" id="login-email" required>
                </div>
                <div class="form-group">
                    <label for="login-password">Пароль</label>
                    <input type="password" id="login-password" required>
                </div>
                <button type="submit">Войти</button>
            </form>
            <div class="switch-form">
                Нет аккаунта? <a id="show-register">Зарегистрироваться</a>
            </div>
        </div>
        
        <!-- Форма регистрации -->
        <div id="register-form" class="form-container hidden">
            <h1>Регистрация</h1>
            <div id="register-message" class="message"></div>
            <form id="registerForm">
                <div class="form-group">
                    <label for="register-name">Имя</label>
                    <input type="text" id="register-name" required>
                </div>
                <div class="form-group">
                    <label for="register-email">Email</label>
                    <input type="email" id="register-email" required>
                </div>
                <div class="form-group">
                    <label for="register-password">Пароль</label>
                    <input type="password" id="register-password" minlength="6" required>
                </div>
                <div class="form-group">
                    <label for="register-confirm-password">Подтвердите пароль</label>
                    <input type="password" id="register-confirm-password" required>
                </div>
                <button type="submit">Зарегистрироваться</button>
            </form>
            <div class="switch-form">
                Уже есть аккаунт? <a id="show-login">Войти</a>
            </div>
        </div>
        
        <!-- Информация о пользователе после входа -->
        <div id="user-info" class="user-info hidden">
            <h2>Добро пожаловать!</h2>
            <p id="user-name"></p>
            <p id="user-email"></p>
            <button class="logout-btn" id="logout-btn">Выйти</button>
        </div>
    </div>

    <script>
        // Элементы DOM
        const loginFormEl = document.getElementById('login-form');
        const registerFormEl = document.getElementById('register-form');
        const userInfoEl = document.getElementById('user-info');
        const showRegisterBtn = document.getElementById('show-register');
        const showLoginBtn = document.getElementById('show-login');
        const loginForm = document.getElementById('loginForm');
        const registerForm = document.getElementById('registerForm');
        const logoutBtn = document.getElementById('logout-btn');
        const loginMessage = document.getElementById('login-message');
        const registerMessage = document.getElementById('register-message');
        const userNameEl = document.getElementById('user-name');
        const userEmailEl = document.getElementById('user-email');

        // Показать форму регистрации
        showRegisterBtn.addEventListener('click', () => {
            loginFormEl.classList.add('hidden');
            registerFormEl.classList.remove('hidden');
            clearMessages();
        });

        // Показать форму входа
        showLoginBtn.addEventListener('click', () => {
            registerFormEl.classList.add('hidden');
            loginFormEl.classList.remove('hidden');
            clearMessages();
        });

        // Обработка формы регистрации
        registerForm.addEventListener('submit', (e) => {
            e.preventDefault();
            
            const name = document.getElementById('register-name').value;
            const email = document.getElementById('register-email').value;
            const password = document.getElementById('register-password').value;
            const confirmPassword = document.getElementById('register-confirm-password').value;
            
            // Валидация
            if (password !== confirmPassword) {
                showMessage(registerMessage, 'Пароли не совпадают', 'error');
                return;
            }
            
            if (password.length < 6) {
                showMessage(registerMessage, 'Пароль должен содержать не менее 6 символов', 'error');
                return;
            }
            
            // Сохраняем пользователя в localStorage
            const users = JSON.parse(localStorage.getItem('users')) || [];
            
            // Проверяем, существует ли уже пользователь с таким email
            if (users.find(user => user.email === email)) {
                showMessage(registerMessage, 'Пользователь с таким email уже зарегистрирован', 'error');
                return;
            }
            
            // Добавляем нового пользователя
            users.push({ name, email, password });
            localStorage.setItem('users', JSON.stringify(users));
            
            showMessage(registerMessage, 'Регистрация прошла успешно! Теперь вы можете войти.', 'success');
            
            // Очищаем форму
            registerForm.reset();
            
            // Переключаемся на форму входа через 2 секунды
            setTimeout(() => {
                registerFormEl.classList.add('hidden');
                loginFormEl.classList.remove('hidden');
                clearMessages();
            }, 2000);
        });

        // Обработка формы входа
        loginForm.addEventListener('submit', (e) => {
            e.preventDefault();
            
            const email = document.getElementById('login-email').value;
            const password = document.getElementById('login-password').value;
            
            // Получаем пользователей из localStorage
            const users = JSON.parse(localStorage.getItem('users')) || [];
            
            // Ищем пользователя с таким email и паролем
            const user = users.find(user => user.email === email && user.password === password);
            
            if (user) {
                // Сохраняем информацию о текущем пользователе
                localStorage.setItem('currentUser', JSON.stringify(user));
                
                // Показываем информацию о пользователе
                showUserInfo(user);
            } else {
                showMessage(loginMessage, 'Неверный email или пароль', 'error');
            }
        });

        // Выход из системы
        logoutBtn.addEventListener('click', () => {
            localStorage.removeItem('currentUser');
            userInfoEl.classList.add('hidden');
            loginFormEl.classList.remove('hidden');
            loginForm.reset();
        });

        // Показать информацию о пользователе
        function showUserInfo(user) {
            userNameEl.textContent = `Имя: ${user.name}`;
            userEmailEl.textContent = `Email: ${user.email}`;
            
            loginFormEl.classList.add('hidden');
            registerFormEl.classList.add('hidden');
            userInfoEl.classList.remove('hidden');
        }

        // Показать сообщение
        function showMessage(element, text, type) {
            element.textContent = text;
            element.className = `message ${type}`;
            element.style.display = 'block';
        }

        // Очистить сообщения
        function clearMessages() {
            loginMessage.style.display = 'none';
            registerMessage.style.display = 'none';
        }

        // Проверить, есть ли уже авторизованный пользователь
        function checkAuthStatus() {
            const currentUser = JSON.parse(localStorage.getItem('currentUser'));
            if (currentUser) {
                showUserInfo(currentUser);
            }
        }

        // Инициализация при загрузке страницы
        window.addEventListener('DOMContentLoaded', () => {
            checkAuthStatus();
        });
    </script>
</body>
</html>
