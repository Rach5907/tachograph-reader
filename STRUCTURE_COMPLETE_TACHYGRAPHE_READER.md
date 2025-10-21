# 🚛 STRUCTURE COMPLÈTE - APPLICATION TACHYGRAPHE READER
## Application 100% GRATUITE pour aider les chauffeurs routiers

```
tachygraphereader/
│
├── 📱 app/
│   ├── src/main/
│   │   ├── AndroidManifest.xml
│   │   ├── java/fr/saw/qthdriver/
│   │   │   │
│   │   │   ├── 🏠 MainActivity.kt                    # ✅ GARDER (gestion USB)
│   │   │   ├── 🏠 BaseActivity.kt                   # ✅ GARDER (notifications)
│   │   │   │
│   │   │   ├── 💉 di/                              # DEPENDENCY INJECTION
│   │   │   │   ├── AppModule.kt
│   │   │   │   ├── HardwareModule.kt               # USB/NFC
│   │   │   │   ├── DatabaseModule.kt               # Room
│   │   │   │   └── NetworkModule.kt                # Certificats ERCA
│   │   │   │
│   │   │   ├── 🎯 domain/                          # BUSINESS LOGIC
│   │   │   │   │
│   │   │   │   ├── model/
│   │   │   │   │   ├── card/
│   │   │   │   │   │   ├── TachographCard.kt
│   │   │   │   │   │   ├── CardIdentification.kt
│   │   │   │   │   │   ├── CardIccIdentification.kt
│   │   │   │   │   │   ├── DriverInfo.kt
│   │   │   │   │   │   └── DrivingLicenceInfo.kt
│   │   │   │   │   │
│   │   │   │   │   ├── activity/
│   │   │   │   │   │   ├── DailyActivity.kt
│   │   │   │   │   │   ├── ActivityPeriod.kt
│   │   │   │   │   │   ├── ActivityType.kt          # enum (REST, WORK, DRIVING, AVAILABILITY)
│   │   │   │   │   │   ├── CardStatus.kt            # enum (INSERTED, NOT_INSERTED)
│   │   │   │   │   │   ├── DrivingStatus.kt         # enum (SOLO, CREW)
│   │   │   │   │   │   └── CardSlot.kt              # enum (DRIVER, CO_DRIVER)
│   │   │   │   │   │
│   │   │   │   │   ├── location/
│   │   │   │   │   │   ├── GeoCoordinates.kt
│   │   │   │   │   │   ├── PlaceRecord.kt
│   │   │   │   │   │   └── GnssPlaceRecord.kt
│   │   │   │   │   │
│   │   │   │   │   ├── vehicle/
│   │   │   │   │   │   └── VehicleUsage.kt
│   │   │   │   │   │
│   │   │   │   │   ├── events/
│   │   │   │   │   │   ├── EventRecord.kt
│   │   │   │   │   │   ├── FaultRecord.kt
│   │   │   │   │   │   ├── EventType.kt             # enum
│   │   │   │   │   │   └── FaultType.kt             # enum
│   │   │   │   │   │
│   │   │   │   │   └── compliance/
│   │   │   │   │       ├── ComplianceViolation.kt
│   │   │   │   │       ├── ComplianceReport.kt
│   │   │   │   │       └── ViolationType.kt         # enum (27 types de violations)
│   │   │   │   │
│   │   │   │   ├── repository/                      # INTERFACES
│   │   │   │   │   ├── CardRepository.kt
│   │   │   │   │   ├── ActivityRepository.kt
│   │   │   │   │   ├── ComplianceRepository.kt
│   │   │   │   │   └── CertificateRepository.kt
│   │   │   │   │
│   │   │   │   └── usecase/                         # USE CASES
│   │   │   │       ├── ReadCardUseCase.kt
│   │   │   │       ├── ParseActivityUseCase.kt
│   │   │   │       ├── AnalyzeComplianceUseCase.kt
│   │   │   │       ├── ExportReportUseCase.kt
│   │   │   │       └── ValidateCertificateUseCase.kt
│   │   │   │
│   │   │   ├── 💾 data/                            # DATA LAYER
│   │   │   │   │
│   │   │   │   ├── hardware/                        # 🔌 ACCÈS MATÉRIEL
│   │   │   │   │   ├── CardReader.kt                # Interface
│   │   │   │   │   ├── UsbCardReaderManager.kt      # ✅ TON CODE ACTUEL
│   │   │   │   │   ├── NfcCardReader.kt             # NFC IsoDep
│   │   │   │   │   ├── ReaderManager.kt             # Auto-détection USB/NFC
│   │   │   │   │   ├── CcidCommand.kt               # Constantes CCID
│   │   │   │   │   ├── SmartCardApdu.kt             # APDU helpers
│   │   │   │   │   ├── SmartCardTransport.kt        # Interface abstraite
│   │   │   │   │   ├── UsbSmartCardTransport.kt     # Implémentation CCID
│   │   │   │   │   └── utils/
│   │   │   │   │       ├── ApduCommand.kt           # SELECT, READ BINARY
│   │   │   │   │       ├── ApduResponse.kt          # SW1, SW2, Data
│   │   │   │   │       └── CcidUtils.kt             # CCID over USB
│   │   │   │   │
│   │   │   │   ├── parser/                          # 📄 PARSING BINAIRE EF
│   │   │   │   │   ├── TachographParser.kt          # Orchestrateur
│   │   │   │   │   ├── EF0501_CardIdentificationParser.kt
│   │   │   │   │   ├── EF0502_CardIccIdentificationParser.kt
│   │   │   │   │   ├── EF0503_DriverCardHolderParser.kt
│   │   │   │   │   ├── EF0504_DrivingLicenceInfoParser.kt
│   │   │   │   │   ├── EF0505_EventsFaultsParser.kt
│   │   │   │   │   ├── EF0506_ActivityParser.kt     # ⚠️ COMPLEXE - Activités
│   │   │   │   │   ├── EF0507_VehicleRecordsParser.kt
│   │   │   │   │   ├── EF0508_PlaceRecordsParser.kt
│   │   │   │   │   ├── EF0509_CurrentUseParser.kt
│   │   │   │   │   ├── EF0510_CertificateParser.kt
│   │   │   │   │   ├── ParserFactory.kt             # Factory pattern
│   │   │   │   │   └── utils/
│   │   │   │   │       ├── ParserUtils.kt
│   │   │   │   │       ├── BcdUtils.kt              # Binary-Coded Decimal
│   │   │   │   │       ├── DateTimeParser.kt        # TimeReal, BCDString
│   │   │   │   │       ├── ByteArrayExtensions.kt
│   │   │   │   │       ├── BinaryReader.kt          # ✅ TON CODE ACTUEL
│   │   │   │   │       ├── DataParsing.kt           # ✅ TON CODE ACTUEL
│   │   │   │   │       ├── DataParsingG2.kt         # ✅ TON CODE ACTUEL
│   │   │   │   │       ├── BitConverter.kt          # ✅ TON CODE ACTUEL
│   │   │   │   │       └── ByteConverter.kt         # ✅ TON CODE ACTUEL
│   │   │   │   │
│   │   │   │   ├── crypto/                          # 🔐 CERTIFICATS & SÉCURITÉ
│   │   │   │   │   ├── CertificateManager.kt
│   │   │   │   │   ├── TachographCertificateParser.kt
│   │   │   │   │   ├── CertificateDownloadService.kt
│   │   │   │   │   ├── TachographV2Validator.kt     # RSA-SHA256
│   │   │   │   │   ├── RootLoader.kt                # ⭐ TON FICHIER ICI
│   │   │   │   │   ├── EncryptionManager.kt         # ✅ TON CODE ACTUEL
│   │   │   │   │   └── assets/                      # ⚠️ Certificats pré-chargés
│   │   │   │   │       ├── certificates/
│   │   │   │   │       │   ├── FR_1146202000000101.bin
│   │   │   │   │       │   ├── FR_1146202000000201.bin
│   │   │   │   │       │   ├── DE_0D4420200E001301.bin
│   │   │   │   │       │   ├── UK_15554B2023FFFF01.bin
│   │   │   │   │       │   └── ... (autres pays)
│   │   │   │   │       └── country_codes.json
│   │   │   │   │
│   │   │   │   ├── compliance/                      # ⚖️ VÉRIFICATION LÉGALE
│   │   │   │   │   ├── ComplianceEngine.kt          # Orchestrateur
│   │   │   │   │   ├── Regulation561Checker.kt      # CE 561/2006
│   │   │   │   │   ├── Directive200215Checker.kt    # 2002/15/CE
│   │   │   │   │   ├── WorkingTimeCalculator.kt     # Calculs temps de travail
│   │   │   │   │   ├── DrivingRestTimeAnalyzer.kt   # Repos/conduite
│   │   │   │   │   ├── ViolationDetector.kt         # Détection infractions
│   │   │   │   │   └── rules/
│   │   │   │   │       ├── DailyDrivingRule.kt      # 9h/jour (10h 2x/semaine)
│   │   │   │   │       ├── WeeklyDrivingRule.kt     # 56h/semaine
│   │   │   │   │       ├── DailyRestRule.kt         # 11h repos
│   │   │   │   │       ├── WeeklyRestRule.kt        # 45h repos
│   │   │   │   │       └── BreakRule.kt             # 45min/4h30
│   │   │   │   │
│   │   │   │   ├── local/                           # 💾 BASE DE DONNÉES ROOM
│   │   │   │   │   ├── TachographDatabase.kt        # Configuration Room
│   │   │   │   │   ├── dao/
│   │   │   │   │   │   ├── CardDao.kt
│   │   │   │   │   │   ├── ActivityDao.kt
│   │   │   │   │   │   ├── ViolationDao.kt
│   │   │   │   │   │   └── DriverDao.kt
│   │   │   │   │   └── entities/
│   │   │   │   │       ├── CardEntity.kt
│   │   │   │   │       ├── ActivityEntity.kt
│   │   │   │   │       ├── ViolationEntity.kt
│   │   │   │   │       └── DriverEntity.kt
│   │   │   │   │
│   │   │   │   ├── mapper/                          # 🔄 CONVERSIONS
│   │   │   │   │   ├── CardMapper.kt                # Entity ↔ Domain
│   │   │   │   │   ├── ActivityMapper.kt
│   │   │   │   │   ├── ComplianceMapper.kt
│   │   │   │   │   └── RealmToDomainMapper.kt       # Migration depuis Realm
│   │   │   │   │
│   │   │   │   └── repository/                      # IMPLÉMENTATIONS
│   │   │   │       ├── CardRepositoryImpl.kt
│   │   │   │       ├── ActivityRepositoryImpl.kt
│   │   │   │       ├── ComplianceRepositoryImpl.kt
│   │   │   │       └── CertificateRepositoryImpl.kt
│   │   │   │
│   │   │   ├── 🎨 presentation/                     # UI JETPACK COMPOSE
│   │   │   │   │
│   │   │   │   ├── theme/
│   │   │   │   │   ├── Color.kt
│   │   │   │   │   ├── Typography.kt
│   │   │   │   │   ├── Shape.kt
│   │   │   │   │   └── Theme.kt
│   │   │   │   │
│   │   │   │   ├── navigation/
│   │   │   │   │   ├── NavGraph.kt
│   │   │   │   │   ├── Screen.kt
│   │   │   │   │   └── NavigationActions.kt
│   │   │   │   │
│   │   │   │   ├── home/                            # Écran d'accueil
│   │   │   │   │   ├── HomeScreen.kt
│   │   │   │   │   ├── HomeViewModel.kt
│   │   │   │   │   └── HomeState.kt
│   │   │   │   │
│   │   │   │   ├── cardreader/                      # Lecture de carte
│   │   │   │   │   ├── CardReaderScreen.kt
│   │   │   │   │   ├── CardReaderViewModel.kt
│   │   │   │   │   ├── CardReaderState.kt
│   │   │   │   │   ├── CardReaderService.kt         # ✅ TON CODE ACTUEL
│   │   │   │   │   └── components/
│   │   │   │   │       ├── UsbDetectionDialog.kt
│   │   │   │   │       ├── NfcDetectionCard.kt
│   │   │   │   │       └── ReadingProgressBar.kt
│   │   │   │   │
│   │   │   │   ├── carddetails/                     # Détails carte
│   │   │   │   │   ├── CardDetailsScreen.kt
│   │   │   │   │   ├── CardDetailsViewModel.kt
│   │   │   │   │   └── components/
│   │   │   │   │       ├── DriverInfoCard.kt
│   │   │   │   │       ├── CardStatusCard.kt
│   │   │   │   │       └── CertificateValidityCard.kt
│   │   │   │   │
│   │   │   │   ├── activity/                        # Activités conducteur
│   │   │   │   │   ├── ActivityScreen.kt
│   │   │   │   │   ├── ActivityViewModel.kt
│   │   │   │   │   └── components/
│   │   │   │   │       ├── ActivityTimeline.kt      # Timeline des activités
│   │   │   │   │       ├── ActivityChart.kt         # Graphique barres
│   │   │   │   │       ├── DailyActivityCard.kt
│   │   │   │   │       └── ActivityFilterBar.kt
│   │   │   │   │
│   │   │   │   ├── compliance/                      # Conformité légale
│   │   │   │   │   ├── ComplianceScreen.kt
│   │   │   │   │   ├── ComplianceViewModel.kt
│   │   │   │   │   └── components/
│   │   │   │   │       ├── ViolationList.kt
│   │   │   │   │       ├── ComplianceChart.kt       # Graphique conformité
│   │   │   │   │       ├── ViolationCard.kt
│   │   │   │   │       └── ComplianceSummaryCard.kt
│   │   │   │   │
│   │   │   │   ├── export/                          # Export rapports
│   │   │   │   │   ├── ExportScreen.kt
│   │   │   │   │   ├── ExportViewModel.kt
│   │   │   │   │   └── components/
│   │   │   │   │       ├── ExportFormatSelector.kt  # PDF, CSV, JSON
│   │   │   │   │       ├── ExportOptionsCard.kt
│   │   │   │   │       └── ExportProgressDialog.kt
│   │   │   │   │
│   │   │   │   ├── settings/                        # Paramètres
│   │   │   │   │   ├── SettingsScreen.kt
│   │   │   │   │   ├── SettingsViewModel.kt
│   │   │   │   │   └── components/
│   │   │   │   │       ├── NotificationSettings.kt
│   │   │   │   │       ├── LanguageSelector.kt
│   │   │   │   │       └── ThemeSelector.kt
│   │   │   │   │
│   │   │   │   └── components/                      # Composants réutilisables
│   │   │   │       ├── AppBar.kt
│   │   │   │       ├── LoadingDialog.kt
│   │   │   │       ├── ErrorDialog.kt
│   │   │   │       ├── SuccessDialog.kt
│   │   │   │       ├── DateRangePicker.kt
│   │   │   │       └── EmptyStateView.kt
│   │   │   │
│   │   │   ├── 🛠️ utils/                           # UTILITAIRES
│   │   │   │   ├── Constants.kt                     # Constantes globales
│   │   │   │   ├── Logger.kt                        # Logging centralisé
│   │   │   │   ├── DateTimeUtils.kt                 # Conversions dates
│   │   │   │   ├── ByteUtils.kt                     # Manipulation bytes
│   │   │   │   ├── FileUtils.kt                     # Gestion fichiers
│   │   │   │   ├── PermissionUtils.kt               # Permissions Android
│   │   │   │   ├── Extensions.kt                    # Extensions Kotlin
│   │   │   │   ├── ExportUtils.kt                   # Export PDF/CSV
│   │   │   │   ├── Hash256.kt                       # ✅ TON CODE ACTUEL
│   │   │   │   ├── Convert.kt                       # Conversion hex/bytes
│   │   │   │   ├── Holder.kt                        # Wrapper données
│   │   │   │   ├── Loader.kt                        # Loading UI
│   │   │   │   ├── RealmManager.kt                  # Migration Realm
│   │   │   │   ├── SharedPreferencesUtils.kt        # Préférences
│   │   │   │   ├── TimeSpan.kt                      # Gestion temps
│   │   │   │   ├── Word.kt                          # Type Word
│   │   │   │   └── cardlib/
│   │   │   │       ├── Validation.kt               # ✅ TON CODE ACTUEL
│   │   │   │       └── ... (autres utilitaires carte)
│   │   │   │
│   │   │   └── 📦 models/                          # MODÈLES EXISTANTS (à migrer)
│   │   │       ├── ActivityChangeInfo.kt            # ✅ TES MODÈLES ACTUELS
│   │   │       ├── ActivityDailyRecords.kt          # ✅ TES MODÈLES ACTUELS
│   │   │       ├── ApplicationIdentification.kt     # ✅ TES MODÈLES ACTUELS
│   │   │       ├── CardChipIdentification.kt        # ✅ TES MODÈLES ACTUELS
│   │   │       ├── CardDownload.kt                  # ✅ TES MODÈLES ACTUELS
│   │   │       ├── CardDriverActivity.kt            # ✅ TES MODÈLES ACTUELS
│   │   │       ├── CardDrivingLicenceInformation.kt # ✅ TES MODÈLES ACTUELS
│   │   │       ├── CardEventData.kt                 # ✅ TES MODÈLES ACTUELS
│   │   │       ├── CardHolderName.kt                # ✅ TES MODÈLES ACTUELS
│   │   │       ├── CardIccIdentification.kt         # ✅ TES MODÈLES ACTUELS
│   │   │       ├── CardIdentification.kt            # ✅ TES MODÈLES ACTUELS
│   │   │       ├── CardNumber.kt                    # ✅ TES MODÈLES ACTUELS
│   │   │       ├── CardVehiclesUsed.kt              # ✅ TES MODÈLES ACTUELS
│   │   │       ├── DataCard.kt                      # ✅ TES MODÈLES ACTUELS
│   │   │       ├── DriverCardHolderIdentification.kt # ✅ TES MODÈLES ACTUELS
│   │   │       ├── Identification.kt                # ✅ TES MODÈLES ACTUELS
│   │   │       ├── LectureHistory.kt                # ✅ TES MODÈLES ACTUELS
│   │   │       └── ... (tous tes autres modèles)
│   │   │
│   │   └── res/                                     # RESOURCES
│   │       ├── values/
│   │       │   ├── strings.xml                      # Textes français
│   │       │   ├── colors.xml                       # Couleurs app
│   │       │   ├── themes.xml                       # Thèmes Material
│   │       │   └── dimens.xml                       # Dimensions
│   │       │
│   │       ├── values-en/
│   │       │   └── strings.xml                      # Textes anglais
│   │       │
│   │       ├── drawable/
│   │       │   ├── ic_nfc.xml                       # Icône NFC
│   │       │   ├── ic_usb.xml                       # Icône USB
│   │       │   ├── ic_card.xml                      # Icône carte
│   │       │   ├── ic_activity.xml                  # Icône activité
│   │       │   ├── ic_compliance.xml                # Icône conformité
│   │       │   └── ic_export.xml                    # Icône export
│   │       │
│   │       ├── mipmap/
│   │       │   ├── ic_launcher.png                  # Icône app (toutes densités)
│   │       │   └── ic_launcher_round.png
│   │       │
│   │       └── xml/
│   │           ├── nfc_tech_filter.xml              # Filtre NFC IsoDep
│   │           └── usb_device_filter.xml            # Filtre USB CCID
│   │
│   ├── 🧪 test/                                     # TESTS UNITAIRES
│   │   └── java/fr/saw/qthdriver/
│   │       ├── parser/
│   │       │   ├── TachographParserTest.kt
│   │       │   ├── EF0506_ActivityParserTest.kt
│   │       │   └── BinaryReaderTest.kt
│   │       │
│   │       ├── compliance/
│   │       │   ├── ComplianceEngineTest.kt
│   │       │   ├── Regulation561CheckerTest.kt
│   │       │   └── ViolationDetectorTest.kt
│   │       │
│   │       └── crypto/
│   │           ├── CertificateManagerTest.kt
│   │           └── TachographV2ValidatorTest.kt
│   │
│   └── 🤖 androidTest/                              # TESTS INSTRUMENTATION
│       └── java/fr/saw/qthdriver/
│           ├── hardware/
│           │   └── UsbCardReaderManagerTest.kt
│           │
│           └── ui/
│               ├── CardReaderScreenTest.kt
│               └── ComplianceScreenTest.kt
│
├── 📋 FICHIERS RACINE
├── build.gradle.kts (Module app)                   # Dépendances
├── build.gradle.kts (Project)                      # Configuration projet
├── settings.gradle.kts                             # Modules
├── gradle.properties                               # Propriétés Gradle
├── local.properties                                # SDK path
├── proguard-rules.pro                             # Obfuscation
├── README.md                                       # Documentation
└── LICENSE                                         # Licence MIT

```

## 🎯 PRIORITÉS DE DÉVELOPPEMENT

### PHASE 1 (2-3 semaines) - CORE
1. **domain/model/*** - Tous les modèles de données
2. **data/hardware/*** - Communication USB + NFC  
3. **data/parser/EF0501-0504** - Parsers essentiels

### PHASE 2 (3-4 semaines) - BUSINESS  
4. **data/parser/EF0505-0510** - Parsers complets
5. **data/compliance/*** - Règles légales européennes
6. **domain/usecase/*** - Cas d'usage métier

### PHASE 3 (2-3 semaines) - UI
7. **presentation/cardreader/*** - Interface lecture
8. **presentation/activity/*** - Écrans activités
9. **presentation/compliance/*** - Interface conformité

### PHASE 4 (1-2 semaines) - FINITION
10. **data/crypto/*** - Certificats ERCA + validation
11. **presentation/export/*** - Export PDF/CSV
12. **Tests + Documentation**

## 🔄 MIGRATION DE TON CODE EXISTANT

### ✅ Fichiers à GARDER et PLACER :
- `MainActivity.kt` → **racine** (gestion USB)
- `BaseActivity.kt` → **racine** (notifications)  
- `UsbCardReaderManager.kt` → **data/hardware/**
- `CardReaderService.kt` → **presentation/cardreader/**
- `EncryptionManager.kt` → **data/crypto/**
- `BinaryReader.kt` → **data/parser/utils/**
- `DataParsing.kt` → **data/parser/utils/**
- `DataParsingG2.kt` → **data/parser/utils/**
- `BitConverter.kt` → **data/parser/utils/**
- `ByteConverter.kt` → **data/parser/utils/**
- `Hash256.kt` → **utils/**
- `Validation.kt` → **utils/cardlib/**
- Tous tes **models/*** → **models/** (migration progressive)

### 📦 Logiciels pour décompiler .jar :
- **JD-GUI** (gratuit, interface graphique)
- **IntelliJ IDEA** (intégré, excellent)
- **Fernflower** (ligne de commande)
- **Procyon** (ligne de commande)

## 🚀 COMMENCER MAINTENANT

1. **Créer la structure** des dossiers
2. **Migrer ton code existant** aux bons emplacements
3. **Commencer par domain/model/** (modèles de données)
4. **Puis data/hardware/** (ton UsbCardReaderManager)
5. **Ensuite data/parser/** (tes parsers existants)

Cette structure te permettra de créer une application **moderne, maintenable et évolutive** pour aider GRATUITEMENT les chauffeurs routiers ! 🚛💚