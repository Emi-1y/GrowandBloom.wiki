## Overview
This wiki defines the programming standards and architecture rules for the project.

# Architecture

## Overview

This project follows a simplified MVC structure:

- Controllers → Handle request flow
- Models → Encapsulate and validate
- Views → Render UI

## Rules

### R01: $viewData Pattern

All data must be sent using `$viewData`.

#### Correct

```php
$viewData = [];
$viewData['plants'] = Plant::all();

return view('plants.index')->with('viewData', $viewData);
```

#### Incorrect

```return view('plants.index', [
    'title' => 'Plant List',
    'plants' => Plant::all(),
]);
```
### R02: Named routes with consistent pattern

All routes must:
- Be explicitly named
- Use singular names
- Use English throughout

#### Correct
```
Route::get('/plants', 'App\Http\Controllers\PlantController@index')
    ->name('plant.index');
```

#### Incorrect
```Route::get('/plants', [PlantController::class, 'index']);
Route::get('/productos', ...)->name('plants.index');
Route::get('/plants/{id}', ...)->name('ver.planta');
```

### R03: Explicit HTTP and no logic in routes
- Routes should only invoke controller methods
- Do not repeat HTTP in the URL when the route method already expresses it. 

#### Correct
```
Route::get('/plants', 'App\Http\Controllers\PlantController@index')
    ->name('plant.index');
```
#### Incorrect
```
Route::get('/plants', function () {
    $plants = Plant::all();
    return view('plants.index', ['plants' => $plants]);
});
```

### R04: All controller methods must be typed
Every controller method must have:
- Parameter types
- Return types

#### Correct
```
public function show(int $id): View
```
#### Incorrect
```
public function index()
```

### R05: Controller responsibility
- There should be one controller for each resource, not one controller handling all. 

### R06: Blank lines and spacing 
- Do not use excessive blank lines.
- Maintain consistent spacing throughout the code. 
- Let the code breathe by using blank space (not excessively).

#### Correct 
```
public function index(): View
{
    $viewData = [];
    $viewData['plants'] = Plant::all();

    return view('plants.index')->with('viewData', $viewData);
}
```
#### Incorrect
```
public function index(): View
{


    $viewData = [];


    $viewData['plants'] = Plant::all();


    return view('plants.index')->with('viewData', $viewData);
}
```

### R08: Getters and setters
- Attributes must not be accessed directly. 

#### Correct
```
$name = $plant->getName();
$plant->setPrice(25.50);
```

#### Incorrect
```
$name = $plant->name;
$plant->price = 25.50;
```

### RF09 — Validation belongs in Form RequestsRF09 — Validation belongs in Form Requests
There should be no validation in the controller or the model. All validation must be in its own FormRequest class, one for each write operation.

#### Correct

php// app/Http/Requests/Product/StoreProductRequest.php
class StoreProductRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true;
    }

    public function rules(): array
    {
        return [
            ‘name’        => [‘required’, ‘string’, ‘max:255’],
            ‘price’       => [‘required’, ‘integer’, ‘min:0’],
            ‘stock’       => [‘required’, ‘integer’, ‘min:0’],
            'category_id' => [‘required’, ‘integer’, ‘exists:categories,id’],
            ‘description’ => [‘nullable’, ‘string’, ‘max:500’],
            ‘image’       => [‘nullable’, ‘string’],
        ];
    }
}
php// app/Http/Controllers/Admin/ProductController.php
public function store(StoreProductRequest $request): RedirectResponse
{
    Product::create($request->validated());

    return redirect()->route(‘admin.product.index’)
        ->with(‘success’, __(‘product.created_successfully’));
}

#### Incorrect

```
php// ProductController.php — direct validation in the controller
public function store(Request $request): RedirectResponse
{
    $request->validate([
        ‘name’  => ‘required|string|max:255’,
        ‘price’ => ‘required|integer|min:0’,
    ]);

    $product = new Product();
    $product

Translated with
```

### R10: Use of blade
- Use blade instead of raw PHP.

#### Correct
```
<ul>
    @foreach ($viewData['plants'] as $plant)
        <li>{{ $plant->getName() }}</li>
    @endforeach
</ul>
```
#### Incorrect
```
<ul>
<?php foreach($plants as $p): ?>
    <li><?php echo $p->name; ?></li>
<?php endforeach; ?>
</ul>
```
### R11: Blade layout inheritance is mandatory

#### Correct 
```
@extends('layouts.app')

@section('title', 'Plant List')

@section('content')
    <h1>Plant List</h1>
@endsection
```
#### Incorrect
```
<!DOCTYPE html>
<html>
<head>
    <title>Plant List</title>
</head>
<body>
    <h1>Plant List</h1>
</body>
</html>
```

### R12: Every table must include timestamps()

#### Correct
```
Schema::create('plants', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->string('type');
    $table->decimal('price', 10, 2);
    $table->string('caution')->nullable();
    $table->text('description')->nullable();
    $table->string('image')->nullable();
    $table->timestamps();
});
```
#### Incorrect
```
Schema::create('plants', function (Blueprint $table) {
    $table->id();
    $table->string('name');
});
```
### R13: All forms must include @csrf

#### Correct
```
<form method="POST" action="{{ route('plant.store') }}">
    @csrf
    <input type="text" name="name">
    <button type="submit">Save</button>
</form>
```
#### Incorrect
```
<form method="POST" action="{{ route('plant.store') }}">
    <input type="text" name="name">
</form>
```
### R14: Language
This project is fully in English, including:
- Route names
- Controller names
- Model names
- Variables
- Method names
- User interface