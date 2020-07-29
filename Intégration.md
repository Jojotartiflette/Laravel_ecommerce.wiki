# Controller & Routes

## Créer une Route
`Route::get('/', 'HomeController@index')-> name('home');`

## Créer un Controller
`php artisan make:controller HomeController`

## retourner une view
`return view('home')`