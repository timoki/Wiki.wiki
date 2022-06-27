# Dagger Hilt
해당 위키를 읽기 전에 DI에 대한 개념을 모른다면 아래 위키를 먼저 읽어볼 것을 추천한다.

[링크 : Dependency-Injection(DI)](https://github.com/doublemedia/timoky/wiki/Dependency-Injection(DI))

안드로이드에서 사용하는 DI 라이브러리는 3가지 종류가 있다.

Dagger, Koin, Hilt 가 있는데 원래는 Dagger 라이브러리를 가장 많이 사용하였다.

하지만 Dagger 라이브러리는 사용하기 어려워 진입장벽이 높았고 이해를 하지 않고 그냥 써봐도 구글링은 필수에 그마저 제대로 설정을 못해 동작을 하지 않는 부분이 많았다.

이때 Koin 이 등장하는데 Koin은 굉장히 쉬운 사용으로 많은 개발자들이 Koin을 사용하기 시작했다.

하지만 Dagger에 비해 Koin은 성능 저하, 속도 저하 등의 문제가 있었기 때문에 좋은 성능으로 개발 할려면 어려운 Dagger를 공부하는 수 밖에 없었다.

어느날 구글은 새로운 DI 라이브러리를 공개 했는데 그게 바로 Hilt 이다.

Hilt는 Dagger를 기반으로 개발된 라이브러리 이지만 Dagger 보다 쉽게 사용 가능하고 안드로이드와 최적화 작업이 되어 있어 성능도 준수하다.

그리고 LifeCycle을 관리할 수 있어 클린 아키텍처를 사용하는 개발자들은 굉장히 좋은 라이브러리이다.

이 문서는 Hilt의 기본 사용법을 정리한다.

# 사용법

### 세팅하기
***
    build.gradle(project)

    buildscript {
      repositories {
        ...
        mavenCentral()
        ...
      }
      dependencies {
        ...
        classpath 'com.google.dagger:hilt-android-gradle-plugin:$hilt_version'
        ...
      }
    }
***
    build.gradle(app)

    plugins {
        id 'dagger.hilt.android.plugin'
        id 'kotlin-kapt' // Kotlin
    }

    dependencies {
        // Java
        implementation 'com.google.dagger:hilt-android:$hilt_version'
        annotationProcessor 'com.google.dagger:hilt-compiler:$hilt_version'

        // Kotlin
        implementation "com.google.dagger:hilt-android:$hilt_version"
        kapt "com.google.dagger:hilt-android-compiler:$hilt_version"
    }
***

먼저 그래들에 Hilt를 설정 해 준다.

***
    // Application
    @HiltAndroidApp
    class ExampleApplication : Application() { 
        ... 
    }

    // Manifest
    <manifest 

        ....

        <application
            android:name=".ExampleApplication"
            ....>

            ....

        </application>
    </manifest>
***

그리고 Application을 상속하는 클래스를 만들고 @HiltAndroidApp 어노테이션을 추가 해 준다.

이렇게 하면 이 앱이 Hilt를 사용한다는 것을 알리고 초기화 하는것이다.

### 모듈(Module) 설정
***
    @Module // 모듈 사용 선언 어노테이션
    @InstallIn(SingletonComponent::class) // 구성요소 인스턴스 생성 및 LifeCycle 설정
    object RemoteDataSourceModule { // Module 생성은 object로 하여야 한다.
        @Singleton // 항상 동일한 인스턴스 제공을 위한 싱글톤 설정
        @Provides // 함수 제공 설정
        fun provideConfigRemoteDataSource(
            service: ConfigService
        ) : ConfigRemoteDataSource = ConfigRemoteDataSourceImpl(service)
    }
***

의존성을 주입해 줄 객체를 모듈로 생성한다.

@Module 어노테이션을 통해 해당 object 파일이 모듈이라는것을 알려준다.

@InstallIn() 어노테이션은 구성요소의 인스턴스를 생성, 삭제하고 LifeCycle을 설정한다.

<html>
<body>
<!--StartFragment--><pre data-ke-type="codeblock">
<b>@InstallIn() 어노테이션으로 설정하는 LifeCycle Component 및 Scope 목록</b>

Component | Scope | 생성되는 시점 | 삭제되는 시점
-- | -- | -- | --
ApplicationComponent | @Singleton | Application#onCreate() | Application#onDestroy()
SingletonComponent | @Singleton | Application#onCreate() | Application#onDestroy()
ActivityRetainedComponent | @ActivityRetainedScoped | Activity#onCreate() | Activity#onDestroy()
ActivityComponent | @ActivityScoped | Activity#onCreate() | Activity#onDestroy()
FragmentComponent | @FragmentScoped | Fragment#onAttach() | Fragment#onDestroy()
ViewComponent | @ViewScoped | View#super() | 제거된 뷰
ViewWithFragmentComponent | @ViewScoped | View#super() | 제거된 뷰
ServiceComponent | @ServiceScoped | Service#onCreate() | Service#onDestroy()
ViewModelComponent | @ViewModelScoped | ViewModel#onCreate() | ViewModel#onCleared()

</body>
</html>

이제 모듈로 설정한 object 파일 안에 의존성을 주입할 객체를 만들면 된다.

@Singleton 어노테이션을 삽입하면 해당 객체를 싱글톤으로 생성하여 동일한 인스턴스를 제공할 수 있다.

@Provides 어노테이션을 삽입하지 않으면 해당 객체는 의존성을 주입할 수 없다 무조건 설정 해주어야 한다.

이렇게 의존성 주입이 필요한 객체들을 모듈화 하면 사용할 준비는 끝났다.

### Hilt로 필드 삽입
***
    @AndroidEntryPoint // 객체 주입 대상 지정
    class MainActivity : AppCompatActivity() {

        private val mBinding: ActivityMainBinding by lazy {
            ActivityMainBinding.inflate(layoutInflater)
        }

        // ViewModel Injection : ViewModel의 의존성 객체를 자동으로 생성
        private val viewModel by viewModels<MainViewModel>()

        ...

        override fun onCreate(savedInstanceState: Bundle?) {
            super.onCreate(savedInstanceState)
            mBinding.mainViewModel = viewModel
            mBinding.lifecycleOwner = this
            setContentView(mBinding.root)
        }

        ...
    }
***
먼저 객체를 주입해 줄 대상에게 @AndroidEntryPoint 어노테이션을 삽입해 주면 의존성이 자동으로 주입된다.

@AndroidEntryPoint 를 추가할 수 있는 Component는 아래와 같다.

* Activity
* Fragment
* View
* Service
* BroadcastReceiver

위 목록을 보면 ViewModel은 @AndroidEntryPoint를 추가할 수 없는데 ViewModel에서는 아래와 같이 사용하면 된다.
***
    @HiltViewModel
    class MainViewModel @Inject constructor(
        private val getDataUseCase: getDataUseCase,
        private val insertDataLocalUseCase: InsertDataLocalUseCase,
        private val updateDataLocalUseCase: updateDataLocalUseCase,
        private val deleteDataLocalUseCase: DeleteDataLocalUseCase
    ): ViewModel() {
        ...
    }
***
@HiltViewModel 어노테이션을 삽입하여 ViewModel에서 객체를 주입하겠다고 선언한다.

그리고 @Inject 어노테이션을 삽입하여 의존성을 주입하는데 여기서 중요한건 생성자 선언(constructor)을 무조건 사용해야 한다는 것이다.

이렇게 Hilt로 의존성이 주입되면 
![image](https://user-images.githubusercontent.com/107375981/175846432-0993a85c-6ca2-44d0-b40a-e0be4a198091.png)
이미지와 같이 아이콘이 표시되는데 이렇게 되면 성공적으로 의존성 주입이 완료된 것이다.

### 그 외
위에 서술한 기능 이외에도 많은 기능이 있지만 전체를 서술하기에는 문서가 너무 길어지기 때문에 자주 사용하는 부분만 서술하였다.

이 외의 기능은 검색을 통해 문서를 참고하면 된다.

[링크 : Hilt 사용법](https://developer.android.com/codelabs/android-hilt#0)

