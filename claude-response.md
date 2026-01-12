# PHP MVC API Framework - Improvement Roadmap

## Phase 1: Foundation & Security (Priority: Critical)

### 1.1 Dependency Injection Container

```
System/Container/Container.php
System/Container/ServiceProvider.php
```

-   Implement PSR-11 compatible container
-   Remove global variables
-   Add singleton/factory binding support

### 1.2 Environment Configuration

```
.env (add to .gitignore)
System/Config/Config.php
System/Config/Env.php
```

-   Use `vlucas/phpdotenv` or custom parser
-   Separate configs per environment
-   Secure sensitive data

### 1.3 Enhanced Security

```
System/Security/Hash.php
System/Security/Encryption.php
System/Security/CSRF.php
System/Validation/Validator.php
```

-   Implement password hashing (bcrypt/argon2)
-   Add CSRF token generation/validation
-   Input validation with rules
-   Rate limiting middleware

### 1.4 Proper Error Handling

```
System/Exceptions/Handler.php
System/Exceptions/HttpException.php
System/Exceptions/ValidationException.php
System/Logging/Logger.php
```

-   Custom exception classes
-   Global exception handler
-   PSR-3 compatible logging
-   Development vs production error display

---

## Phase 2: Database Enhancements

### 2.1 Query Builder

```
System/Database/QueryBuilder.php
System/Database/Grammar.php
```

**Features:**

-   Fluent interface: `select()`, `where()`, `join()`, `orderBy()`
-   Automatic parameter binding
-   Support for complex queries
-   Subquery support

**Example Usage:**

```php
$users = $this->db->table('users')
    ->select('id', 'name', 'email')
    ->where('status', '=', 'active')
    ->where('age', '>', 18)
    ->orderBy('created_at', 'DESC')
    ->limit(10)
    ->get();
```

### 2.2 Database Migrations

```
System/Database/Migration.php
System/Database/Schema.php
System/Database/Blueprint.php
database/migrations/
cli/migrate.php
```

**Migration Example:**

```php
class CreateUsersTable extends Migration {
    public function up() {
        Schema::create('users', function(Blueprint $table) {
            $table->id();
            $table->string('email')->unique();
            $table->string('password');
            $table->timestamps();
        });
    }

    public function down() {
        Schema::drop('users');
    }
}
```

**CLI Commands:**

-   `php cli/migrate.php migrate` - Run migrations
-   `php cli/migrate.php rollback` - Rollback last batch
-   `php cli/migrate.php fresh` - Drop all and re-run
-   `php cli/migrate.php make CreateUsersTable` - Generate migration

### 2.3 Database Seeders

```
System/Database/Seeder.php
database/seeders/
cli/seed.php
```

### 2.4 Model Enhancements

```
System/ORM/Model.php (enhanced)
System/ORM/Relations/HasMany.php
System/ORM/Relations/BelongsTo.php
```

-   Active Record pattern
-   Mass assignment protection
-   Model events (creating, created, updating, etc.)
-   Soft deletes
-   Relationships

---

## Phase 3: Validation System (Like Zod)

### 3.1 Validation Architecture

```
System/Validation/Validator.php
System/Validation/Rules/
System/Validation/ValidationException.php
```

**Implementation Example:**

```php
// System/Validation/Schema.php
class Schema {
    public static function make(array $rules) {
        return new Validator($rules);
    }

    public static function string() {
        return new StringRule();
    }

    public static function number() {
        return new NumberRule();
    }

    public static function email() {
        return new EmailRule();
    }

    public static function array() {
        return new ArrayRule();
    }
}

// Usage in Controller
use System\Validation\Schema;

$schema = Schema::make([
    'name' => Schema::string()->min(3)->max(50)->required(),
    'email' => Schema::email()->required(),
    'age' => Schema::number()->min(18)->max(120),
    'tags' => Schema::array()->of(Schema::string()),
    'address' => Schema::object([
        'street' => Schema::string()->required(),
        'city' => Schema::string()->required(),
        'zip' => Schema::string()->pattern('/^\d{5}$/')
    ])
]);

try {
    $validated = $schema->validate($request->input());
    // Data is valid and sanitized
} catch (ValidationException $e) {
    return $this->send(422, [
        'errors' => $e->getErrors()
    ]);
}
```

### 3.2 Built-in Validation Rules

-   `required()`, `optional()`, `nullable()`
-   `string()`, `number()`, `boolean()`, `array()`, `object()`
-   `min()`, `max()`, `length()`
-   `email()`, `url()`, `ip()`
-   `pattern()` - regex validation
-   `in()`, `notIn()` - enum validation
-   `unique()`, `exists()` - database validation
-   `confirmed()` - password confirmation
-   `custom()` - custom validation functions

---

## Phase 4: Middleware System

### 4.1 Middleware Architecture

```
System/Middleware/Middleware.php
System/Middleware/MiddlewareStack.php
Application/Middleware/
```

**Example Middleware:**

```php
// Application/Middleware/AuthMiddleware.php
class AuthMiddleware implements Middleware {
    public function handle($request, $next) {
        $token = $request->headers['Authorization'] ?? null;

        if (!$token || !$this->validateToken($token)) {
            return response()->json([
                'error' => 'Unauthorized'
            ], 401);
        }

        // Add user to request
        $request->user = $this->getUserFromToken($token);

        return $next($request);
    }
}
```

**Route Usage:**

```php
// Routes/Routes.php
$router->middleware(['auth'])->group(function($router) {
    $router->get('/profile', 'user@profile');
    $router->post('/logout', 'auth@logout');
});

// Or single route
$router->get('/admin', 'admin@dashboard')
    ->middleware(['auth', 'admin']);
```

### 4.2 Built-in Middleware

-   `AuthMiddleware` - JWT/Session authentication
-   `CorsMiddleware` - CORS handling
-   `RateLimitMiddleware` - API rate limiting
-   `ValidationMiddleware` - Request validation
-   `LoggingMiddleware` - Request/response logging
-   `SanitizeInputMiddleware` - XSS protection

---

## Phase 5: Advanced Features

### 5.1 Authentication System

```
System/Auth/Auth.php
System/Auth/JWT.php
System/Auth/Guards/
```

-   JWT token generation/validation
-   Refresh tokens
-   Password reset
-   Email verification

### 5.2 API Resources (Transformers)

```
System/Http/Resources/Resource.php
Application/Resources/
```

**Example:**

```php
class UserResource extends Resource {
    public function toArray() {
        return [
            'id' => $this->id,
            'name' => $this->name,
            'email' => $this->email,
            'created_at' => $this->created_at->format('Y-m-d H:i:s'),
            'posts' => PostResource::collection($this->posts)
        ];
    }
}

// Usage
return $this->send(200, UserResource::make($user));
```

### 5.3 Caching Layer

```
System/Cache/Cache.php
System/Cache/Drivers/FileCache.php
System/Cache/Drivers/RedisCache.php
```

### 5.4 Queue System

```
System/Queue/Queue.php
System/Queue/Jobs/Job.php
System/Queue/Drivers/
```

### 5.5 Event System

```
System/Events/Event.php
System/Events/Listener.php
System/Events/EventDispatcher.php
```

### 5.6 File Storage Abstraction

```
System/Storage/Storage.php
System/Storage/Drivers/LocalStorage.php
System/Storage/Drivers/S3Storage.php
```

---

## Phase 6: Developer Experience

### 6.1 CLI Tool

```
cli/console.php
System/Console/Command.php
System/Console/Kernel.php
```

**Commands:**

-   `make:controller` - Generate controller
-   `make:model` - Generate model
-   `make:migration` - Generate migration
-   `make:middleware` - Generate middleware
-   `make:seeder` - Generate seeder
-   `make:validator` - Generate validation rules
-   `serve` - Start development server

### 6.2 API Documentation

-   Auto-generate OpenAPI/Swagger docs
-   Route listing command
-   API versioning support

### 6.3 Testing Support

```
tests/
System/Testing/TestCase.php
```

-   PHPUnit integration
-   Database factories
-   HTTP testing helpers

---

## Immediate Priority Tasks

### Week 1-2: Critical Security & Foundation

1. ✅ Implement Dependency Injection Container
2. ✅ Add environment configuration (.env)
3. ✅ Fix database layer (prepared statements)
4. ✅ Implement proper exception handling
5. ✅ Add basic logging

### Week 3-4: Database & Validation

6. ✅ Build Query Builder
7. ✅ Implement Migration system
8. ✅ Create Validation system (Zod-like)
9. ✅ Add Database seeders

### Week 5-6: Middleware & Auth

10. ✅ Implement Middleware system
11. ✅ Build authentication (JWT)
12. ✅ Add rate limiting
13. ✅ Improve routing (groups, naming)

### Week 7-8: Advanced Features

14. ✅ API Resources/Transformers
15. ✅ Caching layer
16. ✅ CLI tool for common tasks
17. ✅ Testing framework setup

---

## File Structure After Improvements

```
/
├── Application/
│   ├── Controllers/
│   ├── Models/
│   ├── Middleware/
│   ├── Resources/
│   ├── Validators/
│   └── Services/
│
├── cli/
│   ├── console.php
│   └── commands/
│
├── config/
│   ├── app.php
│   ├── database.php
│   ├── auth.php
│   └── cache.php
│
├── database/
│   ├── migrations/
│   └── seeders/
│
├── Routes/
│   └── api.php
│
├── storage/
│   ├── logs/
│   ├── cache/
│   └── uploads/
│
├── System/
│   ├── Auth/
│   ├── Cache/
│   ├── Config/
│   ├── Console/
│   ├── Container/
│   ├── Database/
│   ├── Events/
│   ├── Exceptions/
│   ├── Http/
│   ├── Logging/
│   ├── Middleware/
│   ├── ORM/
│   ├── Queue/
│   ├── Security/
│   ├── Storage/
│   ├── Testing/
│   ├── Validation/
│   └── Startup.php
│
├── tests/
│   ├── Feature/
│   └── Unit/
│
├── .env.example
├── .gitignore
├── .htaccess
├── composer.json
├── index.php
└── README.md
```

---

## Technology Stack Recommendations

### Required PHP Extensions

-   PDO (already used)
-   OpenSSL (for encryption)
-   JSON (for API responses)
-   Mbstring (for string handling)

### Suggested Composer Packages

```json
{
    "require": {
        "php": "^8.0",
        "vlucas/phpdotenv": "^5.5",
        "monolog/monolog": "^3.0",
        "firebase/php-jwt": "^6.0"
    },
    "require-dev": {
        "phpunit/phpunit": "^10.0"
    }
}
```

---

## Performance Optimization Tips

1. **Opcode Caching**: Enable OPcache in production
2. **Database**: Add indexes, use query caching
3. **Response Caching**: Cache GET endpoints
4. **Lazy Loading**: Load models/services only when needed
5. **Compression**: Enable gzip compression
6. **CDN**: Serve static files from CDN
7. **Database Connection Pooling**: Reuse connections

---

## Security Checklist

-   [ ] Use prepared statements for ALL database queries
-   [ ] Implement CSRF protection for state-changing operations
-   [ ] Add rate limiting to prevent abuse
-   [ ] Validate and sanitize ALL inputs
-   [ ] Use HTTPS in production
-   [ ] Implement proper authentication/authorization
-   [ ] Hash passwords with bcrypt/argon2
-   [ ] Set secure HTTP headers (CSP, HSTS, etc.)
-   [ ] Implement request signing for sensitive APIs
-   [ ] Add API key authentication option
-   [ ] Log security events
-   [ ] Regular security audits

---

## Next Steps

1. Choose which phase to start with (recommend Phase 1)
2. Set up version control (Git)
3. Create development, staging, and production environments
4. Write documentation as you build
5. Add tests for critical functionality
6. Consider using established packages where appropriate (don't reinvent the wheel)

This roadmap will transform your basic MVC framework into a production-ready API framework with modern features!
