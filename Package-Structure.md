```
├── TrashMelody.java
├── beatmap
│   ├── parser
│   │   ├── BeatmapGroup.java
│   │   ├── GameMode.java
│   │   ├── GameModeMapper.java
│   │   ├── beatmap
│   │   │   ├── Beatmap.java
│   │   │   ├── BeatmapDifficulties.java
│   │   │   ├── BeatmapEditorState.java
│   │   │   ├── BeatmapGenerals.java
│   │   │   ├── BeatmapMetadata.java
│   │   │   ├── BreakPeriod.java
│   │   │   ├── HitObject.java
│   │   │   ├── TimingPoint.java
│   │   │   ├── ctb
│   │   │   │   ├── CatchBananas.java
│   │   │   │   ├── CatchBeatmap.java
│   │   │   │   ├── CatchFruit.java
│   │   │   │   ├── CatchObject.java
│   │   │   │   └── CatchSlider.java
│   │   │   ├── mania
│   │   │   │   ├── ManiaBeatmap.java
│   │   │   │   ├── ManiaHold.java
│   │   │   │   ├── ManiaObject.java
│   │   │   │   └── ManiaSingle.java
│   │   │   ├── osu
│   │   │   │   ├── OsuBeatmap.java
│   │   │   │   ├── OsuCircle.java
│   │   │   │   ├── OsuObject.java
│   │   │   │   ├── OsuSlider.java
│   │   │   │   └── OsuSpinner.java
│   │   │   ├── taiko
│   │   │   │   ├── TaikoBeatmap.java
│   │   │   │   ├── TaikoCircle.java
│   │   │   │   ├── TaikoDrumroll.java
│   │   │   │   ├── TaikoObject.java
│   │   │   │   └── TaikoShaker.java
│   │   │   └── trash
│   │   │       ├── TrashEnum.java
│   │   │       └── TrashObject.java
│   │   ├── difficulty
│   │   │   ├── CatchDifficultyCalculator.java
│   │   │   ├── Difficulty.java
│   │   │   ├── DifficultyCalculator.java
│   │   │   ├── ManiaDifficulty.java
│   │   │   ├── ManiaDifficultyCalculator.java
│   │   │   ├── OsuDifficulty.java
│   │   │   ├── OsuDifficultyCalculator.java
│   │   │   ├── TaikoDifficulty.java
│   │   │   └── TaikoDifficultyCalculator.java
│   │   ├── parser
│   │   │   ├── BeatmapException.java
│   │   │   ├── BeatmapParser.java
│   │   │   ├── FilePart.java
│   │   │   ├── FilePartConfig.java
│   │   │   ├── FilePartParser.java
│   │   │   └── hitobjects
│   │   │       ├── CatchParser.java
│   │   │       ├── HitObjectParser.java
│   │   │       ├── ManiaParser.java
│   │   │       ├── OsuParser.java
│   │   │       └── TaikoParser.java
│   │   ├── performance
│   │   │   ├── ManiaPerformanceCalculator.java
│   │   │   ├── OsuPerformanceCalculator.java
│   │   │   ├── Performance.java
│   │   │   ├── PerformanceCalculator.java
│   │   │   ├── TaikoPerformanceCalculator.java
│   │   │   └── scores
│   │   │       ├── Score.java
│   │   │       └── ScoreBuilder.java
│   │   └── utils
│   │       ├── Introsort.java
│   │       ├── MathUtils.java
│   │       ├── Mod.java
│   │       ├── Mods.java
│   │       ├── Quicksort.java
│   │       ├── ScoreVersion.java
│   │       └── Vector2.java
│   └── test
│       ├── TestBeatmap.java
│       └── TestMania.java
├── components
│   ├── CallbackComponent.java
│   ├── CallbackListener.java
│   ├── CollisionComponent.java
│   ├── DestroyComponent.java
│   ├── DispatchComponent.java
│   ├── FallingTrashComponent.java
│   ├── HealthComponent.java
│   ├── HitObjectComponent.java
│   ├── Mapper.java
│   ├── PhysicsComponent.java
│   ├── PlayerComponent.java
│   ├── ScanLineComponent.java
│   ├── ScoringComponent.java
│   ├── StateComponent.java
│   ├── TextureComponent.java
│   ├── TextureRegionComponent.java
│   ├── TimerComponent.java
│   ├── TimerListener.java
│   ├── TransformComponent.java
│   └── TypeComponent.java
├── constants
│   ├── B2Dvars.java
│   ├── BeatmapGroupId.java
│   └── Constants.java
├── entities
│   ├── Dispatcher.java
│   ├── FallingTrash.java
│   ├── HitObjectEntity.java
│   ├── Platform.java
│   ├── Player.java
│   └── ScanLine.java
├── handlers
│   ├── CollisionDetector.java
│   ├── DebugInputProcessor.java
│   └── KeyboardController.java
├── managers
│   ├── Assets.java
│   ├── BeatmapManager.java
│   ├── GameModule.java
│   ├── MusicManager.java
│   ├── ScreenProvider.java
│   ├── StatsManager.java
│   └── TrashManager.java
├── models
│   ├── Building.java
│   ├── Difficulty.java
│   ├── Score.java
│   ├── Song.java
│   └── trashes
│       ├── Trash.java
│       ├── TrashTest.java
│       ├── TrashType.java
│       ├── dangerous
│       │   ├── Cigarette.java
│       │   ├── Hairspray.java
│       │   ├── OilCan.java
│       │   └── Thinner.java
│       ├── general
│       │   ├── CeramicPlate.java
│       │   ├── Pencil.java
│       │   ├── PlasticBag.java
│       │   ├── Rag.java
│       │   └── Toothpaste.java
│       ├── recycle
│       │   ├── Bottle.java
│       │   ├── CardBoard.java
│       │   ├── Glass.java
│       │   ├── Note.java
│       │   ├── Paper.java
│       │   └── PlasticBox.java
│       └── wet
│           ├── Curry.java
│           ├── Donut.java
│           ├── IceCream.java
│           ├── Matcha.java
│           └── Popcorn.java
├── screens
│   ├── CollectionScreen.java
│   ├── GameScreen.java
│   ├── GuideCardScreen.java
│   ├── LazyScreen.java
│   ├── LoadingScreen.java
│   ├── MenuScreen.java
│   ├── NameScreen.java
│   ├── PauseScreen.java
│   ├── ResultScreen.java
│   ├── SandboxScreen.java
│   ├── SettingsScreen.java
│   ├── SplashScreen.java
│   ├── StageSelectScreen.java
│   └── WarningScreen.java
├── src-tree.txt
├── systems
│   ├── AccuracySystem.java
│   ├── CallbackSystem.java
│   ├── CollisionSystem.java
│   ├── ControlSystem.java
│   ├── DestroySystem.java
│   ├── DispatchSystem.java
│   ├── FallingTrashSystem.java
│   ├── HitObjectSystem.java
│   ├── MusicSynchronizeSystem.java
│   ├── PhysicsDebugSystem.java
│   ├── PhysicsSynchronizationSystem.java
│   ├── PhysicsSystem.java
│   ├── PlayerControlSystem.java
│   ├── RenderingSystem.java
│   ├── ScanLineSystem.java
│   ├── ScoringSystem.java
│   ├── Systems.java
│   └── TimerSystem.java
└── utils
    ├── AnimatedImage.java
    ├── Debugger.java
    ├── Environment.java
    ├── Functional.java
    ├── GifDecoder.java
    ├── Grapher.java
    └── RenderingUtils.java
```