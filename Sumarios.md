**Aulas**:
* _09-09-2019_ - [Aula 01 - Apresentação](#aula-01)
* _11-09-2019_ - [Aula 02 - Kotlin](#aula-02)
* _16-09-2019_ - Aula 03 e 04 - Kotlin - laboratório
* _23-09-2019_ - [Aula 05 - Android Intro](#aula-05)
* _23-09-2019_ - [Aula 06 - Android LifeCycle](#aula-06)
* _30-09-2019_ - [Aula 07 - Eventos e _Listeners_](#aula-07)
* _30-09-2019_ - [Aula 08 - _Custom Views_](#aula-08)
* _02-10-2019_ - [Aula 09 - `onSaveInstanceState` e `Serializable` e `Parcelable`](#aula-09)
* _07-10-2019_ - [Aula 10 - `Parcelable`](#aula-10)
* _07-10-2019_ - [Aula 11 - `ViewModel`](#aula-11)
* _07-10-2019_ - [Aula 12 - `RecyclerView`, `ViewHolder` e `Adapter`](#aula-12)
* _14-10-2019_ - Aula 13 e 14 - Laboratorio Trabalho 1
* _16-10-2019_ - [Aula 15 - Android HTTP](#aula-15)
* _21-10-2019_ - Aula 16 e 17 - Laboratorio Trabalho 1
* _23-10-2019_ - [Aula 18 - `ViewModelProvider.Factory` e `Application`](#aula-18)
* _28-10-2019_ - [Aula 19 - `LiveData`](#aula-19)
* _28-10-2019_ - Aula 20 - Laboratorio Trabalho 1
* _30-10-2019_ - [Aula 21 - _UI states_ e _Threading model_](#aula-21)
* _04-11-2019_ - Aula 22 e 23 - Avaliação do Trabalho 1
* _06-11-2019_ - [Aula 24 - _Threading model_ e testes unitários](#aula-24)
* _11-11-2019_ - [Aula 25 - Room e DAO](#aula-25)
* _11-11-2019_ - [Aula 26 - _Repository_ e `MediatorLiveData`](#aula-26)
* _13-11-2019_ - Aula 27 - Laboratorio Trabalho 2
* _18-11-2019_ - [Aula 28 e 29 - Laboratorio Trabalho 2](#aula-28)
* _20-11-2019_ - Aula 30 - Laboratorio Trabalho 2
* _25-11-2019_ - Aula 31 e 32 - Laboratorio Trabalho 2
* _27-11-2019_ - Aula 33 - Laboratorio Trabalho 2
* _02-12-2019_ - [Aula 34 - _Schedule background tasks_](#aula-34)
* _02-12-2019_ - [Aula 35 - Notificações](#aula-35)
* _04-12-2019_ - Aula 36 - Laboratorio Trabalho 3
* _09-12-2019_ - Aula 37 e 38 - Laboratorio Trabalho 3
* _11-12-2019_ - [Aula 39 - `ContentProvider`, `MediaStore`, `MediaPlayer` and Permissions](#aula-39)
* _16-12-2019_ - Aula 40 e 41 - Laboratorio Trabalho 3
* _18-12-2019_ - [Aula 42 - _Foreground_ `Service`](#aula-42)

---

## <a name="aula-01">Aula 01 - Apresentação</a>
_09-09-2019_

* Apresentação.
* Âmbito da disciplina.
* Avaliação teórica e prática (3 entregas).
***
* Introdução ao ambiente de programação em Kotlin
* [Compilador Kotlin de linha de comando (`kotlinc`)](https://kotlinlang.org/docs/tutorials/command-line.html)
* Modelo de execução sobre a JVM
* Exercícios: [Kotlin Koans](https://play.kotlinlang.org/koans/) 

## <a name="aula-02">Aula 02 - Kotlin</a>

* Caracterização geral da linguagem Kotlin:
  * Tipificação estática com inferência de tipos
  * _Object-Oriented_ com suporte para os estilos imperativo e funcional
* Funções: `fun [<parametros de tipo>] <nome> ([parametros formais]) : [tipo retorno] {...}`
* Tipo Função -- notação especial correspondente à assinatura, i.e. `(Tipo de Parametros)` `->` `Tipo Retorno`
* Tipo Função e.g. `(Int) -> String`, `() -> Unit`, entre outros.
* _Typealias_ e.g. `Predicate<T> = (T) -> Boolean`
* **lambdas**: `{ param1, param2, ... -> block }` or `{ block }`
* `it` -- _implicit lambda parameter_
* _Function references_ - `::` like Java
* SAM (_Single Abstract Method_) compatível com lambda 
* _read-only_ (e.g. `listOf()`, `setOf`) `<vs>` _mutable collections_ (e.g. `mutableListOf`, `mutableSetOf`)
***
* `?` for _Nullable_ -- `val variable: Type? = value`
* `?.` -- _safe call_ -- access member only if not `null`. Otherwise returns null.

## <a name="aula-05">Aula 05 - Android Intro</a>

* Resolução do [TPC 2](https://github.com/isel-leic-pdm/PDM-1920-LI52D/wiki/Tpc#tpc-02----kotlin)
***
* _Basic parts_: Manifest, Main Activity e Gradle build;
* `Activity`: _UI Component_ (subclasse de `Context`)
* `Activity`: 
  * **visual** + **comportamento**
  * visual (`src/main/res/layout/...xml`) + comportamento (`src/main/java`)
  * Analogia ao _front-end_ Web: visual (HTML e CSS) + comportamento (Javascript)
* `Activity` -- ciclo de vida, i.e. `Created`, `Started` (visível), `Resumed` (primeiro plano), `Paused`, `Stopped`, etc;
* `Activity` -- métodos "gancho", i.e. `onCreated()`, `onStarted()`, etc

## <a name="aula-06">Aula 06 - Android LifeCycle</a>

* _Actvities_ sao iniciadas por instâncias de `Intent`
* `Intent`: 
  * mensagem assíncrona; 
  * ligação entre componentes (e.g. _Activities_)
* _Main Activity_ `<--` `intent.action.MAIN`
* UI = _Layouts_ + _Widgets_:
  * _Layouts_ = `ViewGroup` objects = _widget containers_
  * _Widgets_ = `View objects` = UI components e.g. botões, caixas de texto, etc
* `ConstraintLayout`
* _Android Studio Layout Editor_ `--->` `activity_...xml`
* `R` - classe gerada dinamicamente com constantes dos identificadores (e.g. `R.id.buttonSend`)

## <a name="aula-07">Aula 07 - Eventos e _Listeners_</a>

* Eventos e _Listeners_ -- `view.setOnClickListener(View -> Unit)`
* `findViewById(@IdRes int id)`
* `Intent` - representa uma mensagem assíncrona; ligação entre componentes (e.g. _Activities_)
   * e.g. `Intent(this, DisplayMessageActivity::class.java)`:
   * _Exlicit_: identifica o tipo da actividade a ser instanciada (`DisplayMessageActivity::class.java`)
   * `putExtra(key, value)` e `getStringExtra(key)`
* `startActivity(intent)`
* _Android Manifest_: `android:parentActivityName` `-->` navegação
* `Activity`: ciclo de vida
* _demo_: _logging lifecycle state transitions_ e.g. `override fun onStart(){...}`
* Intercalação entre estados de _activities_ da mesma App.
* _Lifecycle-Aware Components_ : 
  * `LifecycleOwner` `---->` `LifecycleObserver`
  * `myLifecycleOwner.getLifecycle().addObserver(MyObserver())`
  * e.g. `@OnLifecycleEvent(Lifecycle.Event.ON_START)`

## <a name="aula-08">Aula 08 - _Custom Views_</a>

* _Custom Views_:
  * `constructor(context: Context, attrs: AttributeSet)`
  * _custom drawing_: `onDraw(canvas: Canvas)` e `Paint`
  * _interaction_: `override fun onTouchEvent(event: MotionEvent)`
* Concepção da app `Sketcher`:
  * `SketcherView` `--->*` `Line`  `--->*` `XyPair`
* Implementação de `SketcherView`:

```kotlin
val lines : MutableList<Line> = mutableListOf()
var curr : Line? = null

override fun onDraw(canvas: Canvas) = lines.forEach { it.draw(canvas) }
override fun onTouchEvent(event: MotionEvent): Boolean { ... }
```
***
* **TPC**: Identificar a instrução em falta para que a UI seja actualizada em
resposta da interacção com utilizador.

## <a name="aula-09">Aula 09 - `onSaveInstanceState` e `Serializable` e `Parcelable`</a>

* `Activity` -- `onSaveInstanceState(Bundle)` e `onRestoreInstanceState(Bundle)`
* `Bundle`:
   * Pares chave--valor
   * `put<Primitive>` ou `put<Primitive>Array`
   * Instâncias de tipos complexos `=>` `Serializable` !!! Atenção aos custos !!!
      * Alternativa `Parcelable`
* Implementar `Serializable` em `Line` e `XyPair`
* `View` -- `onSaveInstanceState(): Parcelable` e `onRestoreInstanceState(state: Parcelable)`
* Implementar `Parcelable` em `Line` e `XyPair`: 
   * `writeToParcel(dest: Parcel) : T`
   * `Parcelable.Creator<T>` `::` `createFromParcel(source: Parcel) : T`
   * `Parcelable.Creator<T>` `::` `newArray(int size) : Array<T>`
***
* **TPC**: Completar a implementação de `Parcelable` em `Line`. Substituir `Serializable`
por `Parcelable` em `on<Save|Restores>InstanceState`

## <a name="aula-10">Aula 10 - `Parcelable`</a>

* Implementação de `Parcelable`
* Evitar a criação de um _array_ intermédio.
* Teste unitário para a implementação de `Parcelable`
* !!! Problema: obter uma instância real de `Parcel`? (depende da infra-estrutura Android)
* Robolectric _framework_ -- ambiente Android para os testes unitários.

## <a name="aula-11">Aula 11 - `ViewModel`</a>

* `androidx.lifecycle:lifecycle-viewmodel-ktx:2.1.0`
* Adicionar `ViewModel` a _sketcher_ app:
  * `class SketcherModel : ViewModel()`
  * Mover `lines` para `SketcherViewModel`
* Transformação do desenho da aplicação `Sketcher` para `ViewModel`:
  * `MainActivity` `--->1` `SketcherView` `---->*` `Line` `---->*` `XyPair`
  * `MainActivity` `--->1` `SketcherView` `--->1` **`SketcherViewModel`** `---->*` `Line` `---->*` `XyPair`
* `SketcherView` `--->1` **`SketcherViewModel`** através de:
  * `ViewModelProviders.of(ctx)[SketcherModel::class.java]`
  * Instância de `ViewModel` é gerida pela infra-estrutura.

## <a name="aula-12">Aula 12 - `RecyclerView`, `ViewHolder` e `Adapter`</a>

* `RecyclerView` --  1. _scrolling list_, 2. _large data sets_, 3. _data that frequently changes_
* Dependência _gradle_: `'androidx.recyclerview:recyclerview:1.0.0'`
* `RecyclerView`:
   * _view holder object_:
     * Um objecto por cada elemento visualizado
     * Instância de `RecyclerView.ViewHolder`
     * São instanciados apenas o número de _view holders_ necessários à UI
   * _view holder objects_ -- geridos por _adapters_ -- instâncias de `RecyclerView.Adapter`.
   * _adapter_ -- liga (_binds_) _view holders_ aos seus dados `--->` `onBindViewHolder()`
* Imlementação de `RecyclerView.Adapter`:
  * `class <Name> : RecyclerView.Adapter<ViewHolder_Name>()`
  * `override fun getItemCount()` -- número de elementos na fonte de dados
  * `override fun onBindViewHolder(holder ...)` -- atribui dados ao `holder`
  * `override fun onCreateViewHolder(parent ... )`:
    1. Obtém a `View` correspondente a um _layout_
    2. _Inflate parent_ com a `View` do ponto 1.
    3. Instancia e retorna um novo `ViewHolder`
***
* Implementação da App _GeniuZ_ para apresentação de informações da Last.fm Web API.
* Utilização de `RecyclerView` com implementação de `ArtistAdapter` para dados só em memória (i.e. `Array<ArtistDto>`)
* `LayoutManager` e `LinearLayoutManager`
***
* Android HTTP framework envolve várias acções: 
  1. Construção de um pedido HTTP
  2. Execução
  3. Obtenção da resposta
  4. _Parsing_ _headers_ e _body_ e.g. JSON `=>` Objecto
  5. Actualizar a UI.
* Problema: operações de IO, _parsing_ ou qq trabalho de _background_ não pode ocupar a _UI thread_

## <a name="aula-15">Aula 15 - Android HTTP</a>

* _App Resources_
* Tipos de recursos por pasta, e.g. `layout`, `values`, etc.
* Recursos alternativos `res/<resource_name>-<qualifier>` e.g. `res/values-pt/strings.xml`
***
* App _GeniuZ_ simulação de obtenção dos dados sobre `LastfmWebApiMock`
* `RecyclerView.Adapter::notifyDataSetChanged()`
* Introduzir `ViewModel` para manutenção de estado em reconfiguração
***
* Problema: operações de IO, _parsing_ ou qq trabalho de _background_ não pode ocupar a _UI thread_
* Observar o resultado de executar IO na _main thread_:
  * Exemplo: pedido HTTP bloqueante via `URL` (`LastfmWebApiBlocking`)
  * [NetworkOnMainThreadException](https://developer.android.com/reference/android/os/NetworkOnMainThreadException)
* Distinção entre idioma Sync _versus_ Async: 
  * _Sync_: Resultado `=` Retorno do método `=>` Conclusão da execução do método
  * _Async_: Resultado `!=` Retorno do método
***
* `'com.android.volley:volley:1.1.1'`
* _Volley_ - biblioteca HTPT para Android:
  * `RequestQueue` `---->*` `Request` 
  * Gestão de _worker threads_
  * Entrega a resposta de volta à _main thread_ ( `=>` actualização _safe_ da UI)
* `Volley.newRequestQueue(context)`
* `queue.add(request)`
* `StringRequest(Request.Method,<url>,Response.Listener<String>,Response.ErrorListener)`
* `AndroidManifest.xml`: `<uses-permission android:name="android.permission.INTERNET" />`
* Implementação de `LastfmWebApi` via _Volley_ com API baseada em _callbacks_

## <a name="aula-18">Aula 18 - `ViewModelProvider.Factory` e `Application`</a>

* !!!! **Problema**: Reconfiguração gera novo pedido HTTP na `AlbumsActivity`
* _Refactoring_: mover a propriedade `LastfmWebApi` da `Activity` para o `ViewModel`
* `Activity` `1 -----> 1` `ViewModel`
* `Activity` `-->` `ViewModel` `-->` `LastfmWebApi`
* `=>` `ArtistsViewModel` passa a ser instanciado por um `ViewModelProvider.Factory`
  * e.g. `LasftfmViewModelProviderFactory`
* `Application` -- Classe base para manter o estado global da aplicação.
  * e.g `GeniuzApp` -- para manter uma instância de `LastfmWebApi`
  * Manifesto: `<application android:name=".GeniuzApp"` ... />`
* `ViewModelProviders.of(this, LasftfmViewModelProviderFactory(application as GeniuzApp))`

***
* !!!!! **Problema**: Processamento demorado do pedido HTTP na UI Thread impede a sua actualização (e.g. reconfiguração)
* _Asynchronous Task_ `=`
  * _Computation that runs on a background thread_
  * `+` 
  * _Result published on the UI thread._ 
* `AsyncTask<Params, Progress, Result>`:
  * `doInBackground(args: vararg Params) : Result`
  * `onProgressUpdate(progress: Progress)`
  * `onPostExecute(result: Result)` -- na UI _thread_
* E.g. `MyAsyncTask().execute(arg1, arg2)`
* Pedido HTTP com _parsing_ JSON em _background_ numa `AsyncTask`
* E.g. `AsyncTask<String, Int, SearchDto>()`:
  * `doInBackground(vararg resp: String): SearchDto`
  * `onPostExecute(result: SearchDto) = onSuccess(result)`

## <a name="aula-19">Aula 19 - `LiveData`</a>

* !!!! **Problema**: Reconfiguração no meio do Pedido HTTP `=>` _callback_ para `Activity` _destroyed_
* Simular com `Thread.sleep(...)` na _background thread_ durante parsing da resposta HTTP:
***
* `LiveData`: UI `<->` Data
* `LiveData` `---->*` `Observer`:
   * _Active_ `Observer` `=>` lifecycle in `{ STARTED, RESUMED }`
   * Só são notificados _active observers_
   * `Observer` removido se `DESTROYED` 
* `MutableLiveData<T>`: 
  * `setValue(T)` e `getValue()`
  * `observe(LifecycleOwner, Observer<T>)`
  * `interface Observer<T> { void onChanged(T t);`

## <a name="aula-21">Aula 21 - _UI states_ e _Threading model_</a>

* [Saving UI States ](https://developer.android.com/topic/libraries/architecture/saving-states)
* Coexixtir `ViewModel` com `saveInstanceState` e _intent extras bundle_
* _intent extras bundle_ pode ser usado em vez de  _onSaveInstanceState() bundle_
* `Activity::isChangingConfigurations()` -- detectar se Activity está em reconfiguração.
* Tornar `ArtistsViewModel` `Parcelable` e guardar apenas o nome do artista pesquisado.
***
* _UI thread_ ou _main thread_:
  * Despachar eventos para a UI (e.g. `onTouchEvent`)
  * Instanciar as _activities_
  * NÃO pode ser bloqueada. 
* _worker thread_ ou _backgroung thread_ (_BG thread_):
  * NÃO pode manipular a UI
* `LiveData` -- `setValue` -- só na _UI Thread_. Se chamado numa _BG thread__:
   * `IllegalStateException: Cannot invoke setValue on a background thread`
* `LiveData` -- `postValue`:
   * pode ser chamado numa _BG thread_.
   * submete uma tarefa à _main thread_ para actualização de `value`
* Exemplo: `LastfmWebApi` recebe um callback `doInSucess` em vez de `onSucess`:
   * `AsyncTask` não redifine `onPostExecute` e chama `doInSucess` na _BG thread_
   * Callback passado a `doInSucess` tem que fazer `postValue` 
<a href="https://raw.githubusercontent.com/wiki/isel-leic-pdm/PDM-1920-LI52D/LiveData_postValue.jpg" target="_blank">
   <img src="LiveData_postValue.jpg" width="700px">
</a>

## <a name="aula-24">Aula 24 - _Threading model_ e testes unitários</a>

* Robolectric _framework_ -- ambiente Android para os testes unitários:
   * gradle: `testImplementation 'org.robolectric:robolectric:4.3'`
   * gradle: `android { testOptions { unitTests { includeAndroidResources = true }}}`
     * _unit test_: `@RunWith(RobolectricTestRunner::class)`
     * `ctr = Robolectric.buildActivity(MainActivity::class.java).setup()`
     * `ctr.get()` -- retorna a instância de `Activity` _resumed_
   * gradle: `testImplementation 'androidx.test:core:1.0.0'`
     * `ApplicationProvider.getApplicationContext<Context>()`
   *  ficheiro `robolectric.properties` na pasta `app/src/test/resources` com: `sdk=28`
* Implementação de um teste unitário para `ArtistsViewModel`
* `testImplementation 'org.awaitility:awaitility-kotlin:4.0.1'`
     * `await.pollInSameThread().until { flushForegroundThreadScheduler(); cf.isDone() }`

## <a name="aula-25">Aula 25 - Room e DAO</a>

* DAO - _Data Access Object_
* Outros padrões de acesso a dados: _Active Record_, _Data Mapper_, etc ([PEAA by Martin Fowler](https://martinfowler.com/eaaCatalog/))
* SQLite DataBase
* [ROOM](https://developer.android.com/training/data-storage/room): 
  * Abstracção sobre o SQLite.
  * Segue o idioma DAO.
  * _use case_: _caching_ parcial de dados relevantes.
  * conteúdos sincronizados automaticamente via `LiveData`
* ROOM - `Database` -- ponte de acesso principal à aplicação.
  * classe abstract anotada com `@Database` e que extende de `RoomDatabase`
  * inclui uma lista de **entidades** (clases anotadas com `@Entity`)
  * um método abstracto sem parâmetros que retorna um **DAO** (clases anotadas com `@Dao`)
* A instância de `Database` é obtida em _runtime_ `Room.databaseBuilder()`
* Teste unitário `ArtistDaoTest`
* ROOM _dependencies_:
```
apply plugin: 'kotlin-kapt'
...
implementation "androidx.room:room-runtime:2.2.1"
kapt "androidx.room:room-compiler:2.2.1"
```

## <a name="aula-26">Aula 26 - _Repository_ e `MediatorLiveData`</a>

* Introdução do Repositório entre `ViewModel` e o _DAO_
* Referência ao padrão [_Repository_](https://martinfowler.com/eaaCatalog/repository.html)
* [Guide to app architecture](https://developer.android.com/jetpack/docs/guide)
* Implementação de `ArtistRepository` e `ArtistRepositoryTest`
* DAO com `@Insert(onConflict = OnConflictStrategy.REPLACE)`
* Utilização de `MediatorLiveData` para actualização do `ViewModel`

<a href="https://raw.githubusercontent.com/wiki/isel-leic-pdm/PDM-1920-LI52D/MediatorLiveData.jpg" target="_blank">
   <img src="MediatorLiveData.jpg" width="700px">
</a>

## <a name="aula-28">Aula 28 e 29 - Laboratorio Trabalho 2</a>

* _Room Persistence Library_ `-->` `@Relation`
* _automatically fetch relation entities_
* `@Embedded` - permite propriedades aninhadas (_nested_)
* `@Relation` - aplicado a propriedades de classes (não entidade _aka_ POJO)
  * `parentColumn` -- chave primária nesta classe
  * `entityColumn` -- chave estrangeira na entidade que refere esta classe
* DAO: `@Query("SELECT * FROM artists") fun getAll(): LiveData<List<ArtistAlbums>>`
```kotlin
class ArtistAlbums (
    @Embedded
    var artist: Artist, // Embedded mbid primary key from Artist
    @Relation(parentColumn = "mbid", entityColumn = "artistMbid")
    var albums: List<Album> // Album with an artistMbid property
)
```
***
* _Paging library_
* `PagedList` - _chunks of app's data, or pages_
* `PagedList` `<---` `ViewModel` `--->` `DataSource.Factory` `--->` `DataSource` `--->` `fetch Albums`
* e.g.:
  1. `ViewModel`: `val albums : LiveData<PagedList<Album>> = AlbumDataSourceFactory(artistMbid).toLiveData(50)`
  2. `class AlbumDataSourceFactory(val artisMbid: String): DataSource.Factory<Int, Album>()`
  3. `class AlbumDataSource(val artistMbid: String) : PageKeyedDataSource<Int, Album>()`
* UI: `RecyclerView` `--->` `PagedListAdapter` `--- observe -->` `adapter.submitList(it)` `<---- onChanged ----` `LiveData<PagedList<...>>`
* Dependências: 
  * `implementation "androidx.paging:paging-runtime:2.1.0"`
  * `implementation "androidx.paging:paging-runtime-ktx:2.1.0"`

## <a name="aula-34">Aula 34 - _Schedule background tasks_</a>
 
* Schedule tasks with WorkManager:
  1. `Worker` - defines the _Background task_
  2. `WorkRequest` -- defines _how_ and _when_ should be run: `OneTimeWorkRequest` or `PeriodicWorkRequest`
  3. `WorkManager` --  schedules work
```kotlin
val request = OneTimeWorkRequestBuilder<MyWorkerClass>().build()
WorkManager.getInstance(myContext).enqueue(request)
```
* `MyWorkerClass` extends the `Worker` class:
  * `doWork()` -- run _synchronously_ on a _background_ thread
  * `return Result.success()` -- finishes successfully
  * `return Result.fail()`
  * `return Result.retry()` -- needs to be retried

## <a name="aula-35">Aula 35 - Notificações</a>

**Setup** channel on Application: 
1. `NotificationChannel(String CHANNEL_ID, name, importance)` -- create a notification channel
2. `notificationManager.createNotificationChannel(channel)` -- register your app's notification channel

**Build** and send the notification through the previous channel:
1. `PendingIntent.getActivity (context,requestCode,intent,flags)` -- set the notification's tap action
1. `NotificationCompat.Builder(context, CHANNEL_ID)...` -- set the notification content 
1. `NotificationManagerCompat.from(context).notify(NOTIFICATION_ID, notification)`

## <a name="aula-39">Aula 39 - `ContentProvider`, `MediaStore`, `MediaPlayer` and Permissions</a>

* _Android Components_: `Service`, `Activity`, `BroadcastReceiver` or `ContentProvider`
* `Service` - performs long-running operations in background with _NO user interface_.
* `Service`:
  * _Foreground_ --  noticeable to the user
  * _Background_ -- e.g. `WorkManager` runs deferrable background work 
  * _Bound_ -- it serves another application through IPC 
* Like an `Activity` a `Service` runs a single thread.
* When _Application_ = `Activity` + `Service` `=>` they share the "_main thread_"
* Alternative `IntentService`  uses a worker thread.

***

* [MediaPlayer overview](https://developer.android.com/guide/topics/media/mediaplayer)
* `prepare()` `=>` _fetching_ and _decoding_ media `=>` DON'T do it on UI thread.
* `prepareAsync()` `=>` when done `=>` `onPrepared()` of `OnPreparedListener`
* Configuration: `MediaPlayer.setOnPreparedListener(MediaPlayer.OnPreparedListener)`
* States: _Idle_ `->` _Initialized_ `->` _Prepared_ `->` _Started_ `->` _Stopped_ | _Paused_ | _PlaybackCompleted_
* Releasing: `mediaPlayer?.release(); mediaPlayer = null`
* If you don't release:
  * `W/MediaPlayer-JNI: MediaPlayer finalized without being released`

***

* [Data and file storage overview](https://developer.android.com/training/data-storage)
* [Content provider basics](https://developer.android.com/guide/topics/providers/content-provider-basics)
* `ContentProvider` `-->` `ContentResolver` `-->` `Cursor` 
* `ContentProvider` e.g. [`MediaStore.Audio.Media.EXTERNAL_CONTENT_URI`](https://developer.android.com/training/data-storage/shared/media)
```kotlin
resolver  // ContentResolver
  .query(MediaStore.... /* ContentProvider */, ...)
  ?.use { cursor ->
                while (cursor.moveToNext()) {
                    val title = cursor.getString(0)
                    val artist = cursor.getString(1)
...
```
* `requestPermissions()` `-->` `Activity::onRequestPermissionsResult()`
* [Request App Permissions](https://developer.android.com/training/permissions/requesting)

## <a name="aula-42">Aula 42 - _Foreground_ `Service`</a>

* Demo play tracks from external storage:
  1. Use `MediaPlayer` without `Service` => stops if it looses foreground
  2. Use `MediaPlayer` in a `Service` => stops if the application is destroyed
  2. Use `MediaPlayer` in a _foreground_ `Service` => doesn't stop  
* `<manifest ... ><application ... ><service android:name=".TrackService" />..` 
* _Component_ `->` `startService(Intent)` `->` `onStartCommand(Intent)`
* _Component_ `->` `stopService(Intent)` `->` `onDestroy()`
* _Component_ `->` `startForegroundService` _to run in Foreground_:
  * `<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />`
  * _Service_ must call `->` `startForeground(id, Notification)`
    * otherwise: `Context.startForegroundService() did not then call Service.startForeground()`
