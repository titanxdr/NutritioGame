# 🎮 ARISE - Resumo de Implementação

## Visão Geral

Este documento detalha as alterações necessárias no repositório **OpenNutriTracker** (Flutter) para transformá-lo no aplicativo **ARISE** - um sistema de evolução pessoal gamificado inspirado em Solo Leveling.

---

## 📁 Estrutura de Pastas a Criar

```
lib/
├── features/
│   ├── arise/                          # NOVO - Core do sistema ARISE
│   │   ├── data/
│   │   │   ├── data_source/
│   │   │   │   └── arise_local_data_source.dart
│   │   │   ├── dbo/
│   │   │   │   ├── player_dbo.dart
│   │   │   │   ├── attributes_dbo.dart
│   │   │   │   ├── title_dbo.dart
│   │   │   │   └── mission_dbo.dart
│   │   │   └── repository/
│   │   │       └── arise_repository_impl.dart
│   │   ├── domain/
│   │   │   ├── entity/
│   │   │   │   ├── player_entity.dart
│   │   │   │   ├── attribute_entity.dart
│   │   │   │   ├── rank_entity.dart
│   │   │   │   ├── title_entity.dart
│   │   │   │   ├── mission_entity.dart
│   │   │   │   └── dungeon_entity.dart
│   │   │   ├── repository/
│   │   │   │   └── arise_repository.dart
│   │   │   └── usecase/
│   │   │       ├── calculate_xp_usecase.dart
│   │   │       ├── check_rank_up_usecase.dart
│   │   │       ├── update_attributes_usecase.dart
│   │   │       └── check_title_unlock_usecase.dart
│   │   └── presentation/
│   │       ├── bloc/
│   │       │   ├── player_bloc.dart
│   │       │   ├── missions_bloc.dart
│   │       │   └── achievements_bloc.dart
│   │       └── widgets/
│   │           ├── radar_chart_widget.dart
│   │           ├── rank_badge_widget.dart
│   │           ├── xp_progress_bar.dart
│   │           ├── streak_counter_widget.dart
│   │           └── title_card_widget.dart
│   │
│   ├── hunter_home/                    # NOVO - Substituir Home atual
│   │   ├── presentation/
│   │   │   ├── bloc/
│   │   │   │   └── hunter_home_bloc.dart
│   │   │   ├── widgets/
│   │   │   │   ├── avatar_widget.dart
│   │   │   │   ├── mini_radar_chart.dart
│   │   │   │   └── daily_progress_card.dart
│   │   │   └── hunter_home_page.dart
│   │
│   ├── attributes/                     # NOVO - Tela de Atributos
│   │   ├── presentation/
│   │   │   ├── bloc/
│   │   │   │   └── attributes_bloc.dart
│   │   │   ├── widgets/
│   │   │   │   ├── full_radar_chart.dart
│   │   │   │   └── attribute_detail_card.dart
│   │   │   └── attributes_page.dart
│   │
│   ├── plan/                           # NOVO - Sistema de Plano
│   │   ├── data/
│   │   │   ├── parser/
│   │   │   │   └── markdown_plan_parser.dart
│   │   │   └── repository/
│   │   │       └── plan_repository_impl.dart
│   │   ├── domain/
│   │   │   ├── entity/
│   │   │   │   ├── plan_entity.dart
│   │   │   │   ├── workout_day_entity.dart
│   │   │   │   └── meal_plan_entity.dart
│   │   │   └── usecase/
│   │   │       ├── parse_plan_usecase.dart
│   │   │       └── check_adherence_usecase.dart
│   │   └── presentation/
│   │       ├── bloc/
│   │       │   └── plan_bloc.dart
│   │       ├── widgets/
│   │       │   ├── workout_card.dart
│   │       │   └── meal_checklist.dart
│   │       └── plan_page.dart
│   │
│   ├── achievements/                   # NOVO - Conquistas e Títulos
│   │   ├── presentation/
│   │   │   ├── bloc/
│   │   │   │   └── achievements_bloc.dart
│   │   │   ├── widgets/
│   │   │   │   ├── title_grid.dart
│   │   │   │   └── locked_title_card.dart
│   │   │   └── achievements_page.dart
│   │
│   └── dungeons/                       # NOVO - Sistema de Dungeons
│       ├── domain/
│       │   └── entity/
│       │       └── dungeon_entity.dart
│       └── presentation/
│           ├── bloc/
│           │   └── dungeon_bloc.dart
│           └── dungeon_page.dart
│
├── core/
│   ├── styles/
│   │   ├── arise_colors.dart           # NOVO - Paleta Solo Leveling
│   │   ├── arise_theme.dart            # NOVO - Tema ARISE
│   │   └── arise_animations.dart       # NOVO - Animações especiais
│   └── utils/
│       └── xp_calculator.dart          # NOVO - Cálculos de XP
```

---

## 🗃️ Novos Modelos de Dados (Entities)

### 1. PlayerEntity - Perfil do Jogador

**Arquivo:** `lib/features/arise/domain/entity/player_entity.dart`

```dart
import 'package:equatable/equatable.dart';

enum HunterRank {
  rankE,    // 0 XP
  rankD,    // 3.000 XP
  rankC,    // 6.500 XP
  rankB,    // 11.000 XP
  rankA,    // 16.500 XP
  rankS,    // 23.000 XP
  national, // 29.500 XP
  monarch,  // 36.500 XP
}

class PlayerEntity extends Equatable {
  final String id;
  final String hunterName;
  final int level;
  final int totalXP;
  final HunterRank rank;
  final String? equippedTitleId;
  final int currentStreak;
  final int longestStreak;
  final DateTime createdAt;
  final DateTime lastActiveDate;
  final AttributesEntity attributes;
  final List<String> unlockedTitleIds;

  const PlayerEntity({
    required this.id,
    required this.hunterName,
    required this.level,
    required this.totalXP,
    required this.rank,
    this.equippedTitleId,
    required this.currentStreak,
    required this.longestStreak,
    required this.createdAt,
    required this.lastActiveDate,
    required this.attributes,
    required this.unlockedTitleIds,
  });

  /// Calcula XP necessário para próximo rank
  int get xpForNextRank {
    switch (rank) {
      case HunterRank.rankE: return 3000;
      case HunterRank.rankD: return 6500;
      case HunterRank.rankC: return 11000;
      case HunterRank.rankB: return 16500;
      case HunterRank.rankA: return 23000;
      case HunterRank.rankS: return 29500;
      case HunterRank.national: return 36500;
      case HunterRank.monarch: return 36500; // Max
    }
  }

  /// Multiplicador de XP baseado no streak
  double get streakMultiplier {
    if (currentStreak >= 365) return 1.50;
    if (currentStreak >= 180) return 1.35;
    if (currentStreak >= 90) return 1.25;
    if (currentStreak >= 60) return 1.20;
    if (currentStreak >= 30) return 1.15;
    if (currentStreak >= 14) return 1.10;
    if (currentStreak >= 7) return 1.05;
    return 1.0;
  }

  @override
  List<Object?> get props => [
    id, hunterName, level, totalXP, rank, equippedTitleId,
    currentStreak, longestStreak, attributes, unlockedTitleIds
  ];
}
```

---

### 2. AttributesEntity - Sistema de Atributos

**Arquivo:** `lib/features/arise/domain/entity/attribute_entity.dart`

```dart
import 'package:equatable/equatable.dart';

enum AttributeType {
  strength,    // FOR - Força
  vitality,    // VIT - Vitalidade
  agility,     // AGI - Agilidade
  technique,   // TEC - Técnica
  discipline,  // DIS - Disciplina
  resistance,  // RES - Resistência
}

class AttributeEntity extends Equatable {
  final AttributeType type;
  final int level;          // 0-100
  final int totalPoints;    // Pontos acumulados

  const AttributeEntity({
    required this.type,
    required this.level,
    required this.totalPoints,
  });

  /// Sigla do atributo
  String get abbreviation {
    switch (type) {
      case AttributeType.strength: return 'FOR';
      case AttributeType.vitality: return 'VIT';
      case AttributeType.agility: return 'AGI';
      case AttributeType.technique: return 'TEC';
      case AttributeType.discipline: return 'DIS';
      case AttributeType.resistance: return 'RES';
    }
  }

  /// Pontos necessários para próximo nível
  int get pointsForNextLevel {
    if (level < 25) return 4;
    if (level < 50) return 6;
    if (level < 75) return 8;
    return 10;
  }

  /// Progresso para o próximo nível (0.0 - 1.0)
  double get progressToNextLevel {
    int pointsInCurrentLevel = totalPoints - _pointsForLevel(level);
    return pointsInCurrentLevel / pointsForNextLevel;
  }

  int _pointsForLevel(int lvl) {
    int points = 0;
    for (int i = 1; i <= lvl; i++) {
      if (i <= 25) points += 4;
      else if (i <= 50) points += 6;
      else if (i <= 75) points += 8;
      else points += 10;
    }
    return points;
  }

  @override
  List<Object> get props => [type, level, totalPoints];
}

class AttributesEntity extends Equatable {
  final AttributeEntity strength;
  final AttributeEntity vitality;
  final AttributeEntity agility;
  final AttributeEntity technique;
  final AttributeEntity discipline;
  final AttributeEntity resistance;

  const AttributesEntity({
    required this.strength,
    required this.vitality,
    required this.agility,
    required this.technique,
    required this.discipline,
    required this.resistance,
  });

  /// Lista de todos os atributos para o radar chart
  List<AttributeEntity> get all => [
    strength, vitality, agility, technique, discipline, resistance
  ];

  /// Média dos níveis (para cálculo de rank)
  double get averageLevel {
    return (strength.level + vitality.level + agility.level +
            technique.level + discipline.level + resistance.level) / 6;
  }

  @override
  List<Object> get props => [
    strength, vitality, agility, technique, discipline, resistance
  ];
}
```

---

### 3. TitleEntity - Sistema de Títulos

**Arquivo:** `lib/features/arise/domain/entity/title_entity.dart`

```dart
import 'package:equatable/equatable.dart';

enum TitleRarity {
  common,     // Cinza
  uncommon,   // Verde
  rare,       // Azul
  epic,       // Roxo
  legendary,  // Dourado
  unique,     // Especial
}

enum TitlePath {
  fighter,        // Caminho do Lutador
  transformation, // Caminho da Transformação
  discipline,     // Caminho da Disciplina
  runner,         // Caminho do Corredor
  strength,       // Caminho da Força
  special,        // Títulos Especiais
}

class TitleEntity extends Equatable {
  final String id;
  final String name;
  final String description;
  final TitleRarity rarity;
  final TitlePath path;
  final AttributeType? bonusAttribute;
  final double bonusPercentage;
  final TitleRequirement requirement;
  final bool isUnlocked;
  final DateTime? unlockedAt;

  const TitleEntity({
    required this.id,
    required this.name,
    required this.description,
    required this.rarity,
    required this.path,
    this.bonusAttribute,
    required this.bonusPercentage,
    required this.requirement,
    this.isUnlocked = false,
    this.unlockedAt,
  });

  @override
  List<Object?> get props => [
    id, name, rarity, path, isUnlocked, unlockedAt
  ];
}

class TitleRequirement extends Equatable {
  final TitleRequirementType type;
  final int targetValue;
  final int currentValue;

  const TitleRequirement({
    required this.type,
    required this.targetValue,
    this.currentValue = 0,
  });

  double get progress => currentValue / targetValue;
  bool get isComplete => currentValue >= targetValue;

  @override
  List<Object> get props => [type, targetValue, currentValue];
}

enum TitleRequirementType {
  fightPresences,      // Presenças em aulas de luta
  weightLost,          // Kg perdidos
  streakDays,          // Dias de streak
  totalKmRun,          // Km corridos totais
  strengthWorkouts,    // Treinos de força
  competitionWins,     // Vitórias em competição
  dietAdherence,       // Dias 100% dieta
  // ... outros tipos
}
```

---

### 4. MissionEntity - Sistema de Missões

**Arquivo:** `lib/features/arise/domain/entity/mission_entity.dart`

```dart
import 'package:equatable/equatable.dart';

enum MissionType {
  daily,
  weekly,
  monthly,
}

enum MissionStatus {
  pending,
  inProgress,
  completed,
  failed,
}

class MissionEntity extends Equatable {
  final String id;
  final String title;
  final String description;
  final MissionType type;
  final MissionStatus status;
  final int xpReward;
  final Map<AttributeType, int> attributeRewards;
  final MissionRequirement requirement;
  final DateTime? completedAt;
  final DateTime expiresAt;

  const MissionEntity({
    required this.id,
    required this.title,
    required this.description,
    required this.type,
    required this.status,
    required this.xpReward,
    required this.attributeRewards,
    required this.requirement,
    this.completedAt,
    required this.expiresAt,
  });

  bool get isExpired => DateTime.now().isAfter(expiresAt);

  @override
  List<Object?> get props => [
    id, title, type, status, xpReward, completedAt
  ];
}

class MissionRequirement extends Equatable {
  final String description;
  final int targetValue;
  final int currentValue;

  const MissionRequirement({
    required this.description,
    required this.targetValue,
    this.currentValue = 0,
  });

  double get progress =>
    targetValue > 0 ? (currentValue / targetValue).clamp(0.0, 1.0) : 0.0;

  @override
  List<Object> get props => [description, targetValue, currentValue];
}
```

---

### 5. PlanEntity - Sistema de Plano Personalizado

**Arquivo:** `lib/features/plan/domain/entity/plan_entity.dart`

```dart
import 'package:equatable/equatable.dart';

class PlanEntity extends Equatable {
  final String id;
  final String rawMarkdown;
  final PersonalInfo personalInfo;
  final Map<int, WorkoutDayEntity> weeklyWorkouts; // 1-7 (Mon-Sun)
  final List<MealPlanEntity> dailyMeals;
  final List<String> weeklyGoals;
  final DateTime createdAt;
  final DateTime? lastModified;

  const PlanEntity({
    required this.id,
    required this.rawMarkdown,
    required this.personalInfo,
    required this.weeklyWorkouts,
    required this.dailyMeals,
    required this.weeklyGoals,
    required this.createdAt,
    this.lastModified,
  });

  /// Retorna o treino de hoje baseado no dia da semana
  WorkoutDayEntity? get todayWorkout {
    int weekday = DateTime.now().weekday;
    return weeklyWorkouts[weekday];
  }

  @override
  List<Object?> get props => [id, rawMarkdown, createdAt];
}

class PersonalInfo extends Equatable {
  final double currentWeight;
  final double targetWeight;
  final String objective;

  const PersonalInfo({
    required this.currentWeight,
    required this.targetWeight,
    required this.objective,
  });

  double get weightToLose => currentWeight - targetWeight;

  @override
  List<Object> get props => [currentWeight, targetWeight, objective];
}

class WorkoutDayEntity extends Equatable {
  final int dayOfWeek;
  final String workoutType;
  final String description;
  final int durationMinutes;
  final String? location;
  final AttributeType primaryAttribute;

  const WorkoutDayEntity({
    required this.dayOfWeek,
    required this.workoutType,
    required this.description,
    required this.durationMinutes,
    this.location,
    required this.primaryAttribute,
  });

  @override
  List<Object?> get props => [dayOfWeek, workoutType, durationMinutes];
}

class MealPlanEntity extends Equatable {
  final String mealType;
  final String time;
  final List<String> foods;

  const MealPlanEntity({
    required this.mealType,
    required this.time,
    required this.foods,
  });

  @override
  List<Object> get props => [mealType, time, foods];
}
```

---

## 🗄️ Alterações no Banco de Dados (Hive)

### Arquivo a Modificar: `lib/core/utils/hive_db_provider.dart`

```dart
// ADICIONAR novos boxes
class HiveDBProvider {
  // Boxes existentes...
  static const String _configBoxName = 'configBox';
  static const String _intakeBoxName = 'intakeBox';
  static const String _userActivityBoxName = 'userActivityBox';
  static const String _userBoxName = 'userBox';
  static const String _trackedDayBoxName = 'trackedDayBox';

  // NOVOS BOXES ARISE
  static const String _playerBoxName = 'playerBox';
  static const String _titlesBoxName = 'titlesBox';
  static const String _missionsBoxName = 'missionsBox';
  static const String _planBoxName = 'planBox';
  static const String _dungeonBoxName = 'dungeonBox';

  Future<void> init() async {
    // Registrar novos adapters
    Hive.registerAdapter(PlayerDBOAdapter());
    Hive.registerAdapter(AttributesDBOAdapter());
    Hive.registerAdapter(TitleDBOAdapter());
    Hive.registerAdapter(MissionDBOAdapter());
    Hive.registerAdapter(PlanDBOAdapter());
    Hive.registerAdapter(DungeonDBOAdapter());

    // Abrir novos boxes
    await Hive.openBox<PlayerDBO>(_playerBoxName, encryptionCipher: cipher);
    await Hive.openBox<TitleDBO>(_titlesBoxName, encryptionCipher: cipher);
    await Hive.openBox<MissionDBO>(_missionsBoxName, encryptionCipher: cipher);
    await Hive.openBox<PlanDBO>(_planBoxName, encryptionCipher: cipher);
    await Hive.openBox<DungeonDBO>(_dungeonBoxName, encryptionCipher: cipher);
  }
}
```

### Novo DBO: `lib/features/arise/data/dbo/player_dbo.dart`

```dart
import 'package:hive/hive.dart';

part 'player_dbo.g.dart';

@HiveType(typeId: 20) // Usar IDs não conflitantes
class PlayerDBO extends HiveObject {
  @HiveField(0)
  String id;

  @HiveField(1)
  String hunterName;

  @HiveField(2)
  int level;

  @HiveField(3)
  int totalXP;

  @HiveField(4)
  int rankIndex; // Enum index

  @HiveField(5)
  String? equippedTitleId;

  @HiveField(6)
  int currentStreak;

  @HiveField(7)
  int longestStreak;

  @HiveField(8)
  DateTime createdAt;

  @HiveField(9)
  DateTime lastActiveDate;

  @HiveField(10)
  AttributesDBO attributes;

  @HiveField(11)
  List<String> unlockedTitleIds;

  PlayerDBO({
    required this.id,
    required this.hunterName,
    required this.level,
    required this.totalXP,
    required this.rankIndex,
    this.equippedTitleId,
    required this.currentStreak,
    required this.longestStreak,
    required this.createdAt,
    required this.lastActiveDate,
    required this.attributes,
    required this.unlockedTitleIds,
  });
}

@HiveType(typeId: 21)
class AttributesDBO extends HiveObject {
  @HiveField(0)
  int strengthLevel;
  @HiveField(1)
  int strengthPoints;

  @HiveField(2)
  int vitalityLevel;
  @HiveField(3)
  int vitalityPoints;

  @HiveField(4)
  int agilityLevel;
  @HiveField(5)
  int agilityPoints;

  @HiveField(6)
  int techniqueLevel;
  @HiveField(7)
  int techniquePoints;

  @HiveField(8)
  int disciplineLevel;
  @HiveField(9)
  int disciplinePoints;

  @HiveField(10)
  int resistanceLevel;
  @HiveField(11)
  int resistancePoints;

  AttributesDBO({
    required this.strengthLevel,
    required this.strengthPoints,
    required this.vitalityLevel,
    required this.vitalityPoints,
    required this.agilityLevel,
    required this.agilityPoints,
    required this.techniqueLevel,
    required this.techniquePoints,
    required this.disciplineLevel,
    required this.disciplinePoints,
    required this.resistanceLevel,
    required this.resistancePoints,
  });
}
```

---

## 🎨 Novo Sistema de Cores e Tema

### Novo Arquivo: `lib/core/styles/arise_colors.dart`

```dart
import 'package:flutter/material.dart';

/// Paleta de cores inspirada em Solo Leveling
class AriseColors {
  AriseColors._();

  // Backgrounds
  static const Color bgPrimary = Color(0xFF0A0A0F);
  static const Color bgSecondary = Color(0xFF12121A);
  static const Color bgCard = Color(0xFF1A1A2E);

  // Accent Colors
  static const Color accentPrimary = Color(0xFF6366F1);
  static const Color accentSecondary = Color(0xFF8B5CF6);
  static const Color accentGlow = Color(0xFFA855F7);
  static const Color accentCyan = Color(0xFF22D3EE);

  // Rank Colors
  static const Color rankE = Color(0xFF6B7280);
  static const Color rankD = Color(0xFF22C55E);
  static const Color rankC = Color(0xFF3B82F6);
  static const Color rankB = Color(0xFF8B5CF6);
  static const Color rankA = Color(0xFFF59E0B);
  static const Color rankS = Color(0xFFEF4444);
  static const Color rankNational = Color(0xFF000000);
  static const Color rankMonarch = Color(0xFF581C87);

  // Rarity Colors
  static const Color rarityCommon = Color(0xFF9CA3AF);
  static const Color rarityUncommon = Color(0xFF22C55E);
  static const Color rarityRare = Color(0xFF3B82F6);
  static const Color rarityEpic = Color(0xFFA855F7);
  static const Color rarityLegendary = Color(0xFFF59E0B);

  // Text
  static const Color textPrimary = Color(0xFFF1F5F9);
  static const Color textSecondary = Color(0xFF94A3B8);
  static const Color textMuted = Color(0xFF475569);

  // Status
  static const Color success = Color(0xFF22C55E);
  static const Color warning = Color(0xFFF59E0B);
  static const Color danger = Color(0xFFEF4444);
  static const Color info = Color(0xFF3B82F6);

  /// Retorna a cor do rank
  static Color getRankColor(HunterRank rank) {
    switch (rank) {
      case HunterRank.rankE: return rankE;
      case HunterRank.rankD: return rankD;
      case HunterRank.rankC: return rankC;
      case HunterRank.rankB: return rankB;
      case HunterRank.rankA: return rankA;
      case HunterRank.rankS: return rankS;
      case HunterRank.national: return rankNational;
      case HunterRank.monarch: return rankMonarch;
    }
  }

  /// Retorna a cor da raridade
  static Color getRarityColor(TitleRarity rarity) {
    switch (rarity) {
      case TitleRarity.common: return rarityCommon;
      case TitleRarity.uncommon: return rarityUncommon;
      case TitleRarity.rare: return rarityRare;
      case TitleRarity.epic: return rarityEpic;
      case TitleRarity.legendary: return rarityLegendary;
      case TitleRarity.unique: return accentCyan;
    }
  }
}
```

### Novo Arquivo: `lib/core/styles/arise_theme.dart`

```dart
import 'package:flutter/material.dart';
import 'arise_colors.dart';

class AriseTheme {
  AriseTheme._();

  static ThemeData get darkTheme {
    return ThemeData(
      useMaterial3: true,
      brightness: Brightness.dark,
      scaffoldBackgroundColor: AriseColors.bgPrimary,

      colorScheme: const ColorScheme.dark(
        primary: AriseColors.accentPrimary,
        secondary: AriseColors.accentSecondary,
        surface: AriseColors.bgCard,
        background: AriseColors.bgPrimary,
        error: AriseColors.danger,
        onPrimary: AriseColors.textPrimary,
        onSecondary: AriseColors.textPrimary,
        onSurface: AriseColors.textPrimary,
        onBackground: AriseColors.textPrimary,
      ),

      cardTheme: CardTheme(
        color: AriseColors.bgCard,
        elevation: 0,
        shape: RoundedRectangleBorder(
          borderRadius: BorderRadius.circular(16),
          side: BorderSide(
            color: AriseColors.accentPrimary.withOpacity(0.3),
          ),
        ),
      ),

      appBarTheme: const AppBarTheme(
        backgroundColor: AriseColors.bgPrimary,
        foregroundColor: AriseColors.textPrimary,
        elevation: 0,
      ),

      bottomNavigationBarTheme: const BottomNavigationBarThemeData(
        backgroundColor: AriseColors.bgSecondary,
        selectedItemColor: AriseColors.accentPrimary,
        unselectedItemColor: AriseColors.textMuted,
      ),

      textTheme: const TextTheme(
        headlineLarge: TextStyle(
          fontFamily: 'Rajdhani',
          fontWeight: FontWeight.bold,
          color: AriseColors.textPrimary,
        ),
        headlineMedium: TextStyle(
          fontFamily: 'Rajdhani',
          fontWeight: FontWeight.bold,
          color: AriseColors.textPrimary,
        ),
        bodyLarge: TextStyle(
          fontFamily: 'Inter',
          color: AriseColors.textPrimary,
        ),
        bodyMedium: TextStyle(
          fontFamily: 'Inter',
          color: AriseColors.textSecondary,
        ),
        labelLarge: TextStyle(
          fontFamily: 'RobotoMono',
          color: AriseColors.textPrimary,
        ),
      ),
    );
  }
}
```

---

## 📊 Widget do Radar Chart

### Novo Arquivo: `lib/features/arise/presentation/widgets/radar_chart_widget.dart`

```dart
import 'package:flutter/material.dart';
import 'dart:math';
import '../../domain/entity/attribute_entity.dart';
import '../../../core/styles/arise_colors.dart';

class RadarChartWidget extends StatelessWidget {
  final AttributesEntity attributes;
  final double size;
  final bool showLabels;
  final bool animated;

  const RadarChartWidget({
    super.key,
    required this.attributes,
    this.size = 200,
    this.showLabels = true,
    this.animated = true,
  });

  @override
  Widget build(BuildContext context) {
    return SizedBox(
      width: size,
      height: size,
      child: CustomPaint(
        painter: RadarChartPainter(
          attributes: attributes,
          showLabels: showLabels,
        ),
      ),
    );
  }
}

class RadarChartPainter extends CustomPainter {
  final AttributesEntity attributes;
  final bool showLabels;

  RadarChartPainter({
    required this.attributes,
    this.showLabels = true,
  });

  @override
  void paint(Canvas canvas, Size size) {
    final center = Offset(size.width / 2, size.height / 2);
    final radius = size.width / 2 - 30;
    final attrs = attributes.all;
    final angle = (2 * pi) / attrs.length;

    // Desenhar grid hexagonal
    _drawGrid(canvas, center, radius, attrs.length);

    // Desenhar polígono de valores
    _drawValuePolygon(canvas, center, radius, attrs, angle);

    // Desenhar labels
    if (showLabels) {
      _drawLabels(canvas, center, radius, attrs, angle);
    }
  }

  void _drawGrid(Canvas canvas, Offset center, double radius, int sides) {
    final paint = Paint()
      ..color = AriseColors.accentPrimary.withOpacity(0.2)
      ..style = PaintingStyle.stroke
      ..strokeWidth = 1;

    // Desenhar 5 níveis de grid
    for (int level = 1; level <= 5; level++) {
      final levelRadius = radius * (level / 5);
      final path = Path();

      for (int i = 0; i <= sides; i++) {
        final angle = (2 * pi / sides) * i - pi / 2;
        final point = Offset(
          center.dx + levelRadius * cos(angle),
          center.dy + levelRadius * sin(angle),
        );

        if (i == 0) {
          path.moveTo(point.dx, point.dy);
        } else {
          path.lineTo(point.dx, point.dy);
        }
      }

      path.close();
      canvas.drawPath(path, paint);
    }

    // Desenhar linhas do centro
    for (int i = 0; i < sides; i++) {
      final angle = (2 * pi / sides) * i - pi / 2;
      final endPoint = Offset(
        center.dx + radius * cos(angle),
        center.dy + radius * sin(angle),
      );
      canvas.drawLine(center, endPoint, paint);
    }
  }

  void _drawValuePolygon(
    Canvas canvas,
    Offset center,
    double radius,
    List<AttributeEntity> attrs,
    double angle,
  ) {
    final fillPaint = Paint()
      ..color = AriseColors.accentPrimary.withOpacity(0.3)
      ..style = PaintingStyle.fill;

    final strokePaint = Paint()
      ..color = AriseColors.accentGlow
      ..style = PaintingStyle.stroke
      ..strokeWidth = 2;

    final path = Path();

    for (int i = 0; i <= attrs.length; i++) {
      final index = i % attrs.length;
      final value = attrs[index].level / 100; // Normalizado 0-1
      final currentAngle = angle * i - pi / 2;
      final point = Offset(
        center.dx + radius * value * cos(currentAngle),
        center.dy + radius * value * sin(currentAngle),
      );

      if (i == 0) {
        path.moveTo(point.dx, point.dy);
      } else {
        path.lineTo(point.dx, point.dy);
      }
    }

    path.close();
    canvas.drawPath(path, fillPaint);
    canvas.drawPath(path, strokePaint);

    // Desenhar pontos nos vértices
    final pointPaint = Paint()
      ..color = AriseColors.accentCyan
      ..style = PaintingStyle.fill;

    for (int i = 0; i < attrs.length; i++) {
      final value = attrs[i].level / 100;
      final currentAngle = angle * i - pi / 2;
      final point = Offset(
        center.dx + radius * value * cos(currentAngle),
        center.dy + radius * value * sin(currentAngle),
      );
      canvas.drawCircle(point, 4, pointPaint);
    }
  }

  void _drawLabels(
    Canvas canvas,
    Offset center,
    double radius,
    List<AttributeEntity> attrs,
    double angle,
  ) {
    final textStyle = TextStyle(
      color: AriseColors.textPrimary,
      fontSize: 12,
      fontWeight: FontWeight.bold,
      fontFamily: 'RobotoMono',
    );

    for (int i = 0; i < attrs.length; i++) {
      final attr = attrs[i];
      final currentAngle = angle * i - pi / 2;
      final labelRadius = radius + 20;
      final position = Offset(
        center.dx + labelRadius * cos(currentAngle),
        center.dy + labelRadius * sin(currentAngle),
      );

      final textSpan = TextSpan(
        text: '${attr.abbreviation}: ${attr.level}',
        style: textStyle,
      );

      final textPainter = TextPainter(
        text: textSpan,
        textDirection: TextDirection.ltr,
      );

      textPainter.layout();
      textPainter.paint(
        canvas,
        Offset(
          position.dx - textPainter.width / 2,
          position.dy - textPainter.height / 2,
        ),
      );
    }
  }

  @override
  bool shouldRepaint(covariant CustomPainter oldDelegate) => true;
}
```

---

## 🧮 Calculador de XP

### Novo Arquivo: `lib/core/utils/xp_calculator.dart`

```dart
import '../features/arise/domain/entity/attribute_entity.dart';
import '../features/arise/domain/entity/player_entity.dart';

class XPCalculator {
  XPCalculator._();

  /// Calcula XP ganho por completar treino do plano
  static XPReward calculateWorkoutXP({
    required AttributeType workoutType,
    required bool completedAsPlanned,
    required int durationMinutes,
    required bool isPersonalRecord,
  }) {
    int xp = 0;
    Map<AttributeType, int> attributePoints = {};

    if (completedAsPlanned) {
      // Treino completo conforme plano
      xp += 15;
      attributePoints[workoutType] = 3;
      attributePoints[AttributeType.discipline] = 2;
    } else {
      // Treino parcial
      xp += 5;
      attributePoints[workoutType] = 1;
      attributePoints[AttributeType.discipline] = 1;
    }

    // Bônus por duração
    if (durationMinutes > 60) {
      xp += 10;
      attributePoints[AttributeType.resistance] =
        (attributePoints[AttributeType.resistance] ?? 0) + 2;
    }
    if (durationMinutes > 90) {
      xp += 10;
      attributePoints[AttributeType.resistance] =
        (attributePoints[AttributeType.resistance] ?? 0) + 2;
    }

    // Bônus por PR
    if (isPersonalRecord) {
      xp += 25;
      attributePoints[workoutType] =
        (attributePoints[workoutType] ?? 0) + 5;
    }

    return XPReward(xp: xp, attributePoints: attributePoints);
  }

  /// Calcula XP ganho por adesão à dieta
  static XPReward calculateDietXP({
    required double adherencePercentage,
    required bool allMealsLogged,
  }) {
    int xp = 0;
    Map<AttributeType, int> attributePoints = {};

    // Registro de refeições
    if (allMealsLogged) {
      xp += 5;
      attributePoints[AttributeType.vitality] = 1;
    }

    // Adesão à dieta
    if (adherencePercentage >= 100) {
      xp += 15;
      attributePoints[AttributeType.vitality] =
        (attributePoints[AttributeType.vitality] ?? 0) + 3;
      attributePoints[AttributeType.discipline] = 2;
    } else if (adherencePercentage >= 80) {
      xp += 8;
      attributePoints[AttributeType.vitality] =
        (attributePoints[AttributeType.vitality] ?? 0) + 1;
      attributePoints[AttributeType.discipline] = 1;
    }

    return XPReward(xp: xp, attributePoints: attributePoints);
  }

  /// Calcula XP de streak
  static XPReward calculateStreakXP(int streakDays) {
    int xp = 5; // Base por manter streak
    int disciplinePoints = 1;

    // Bônus por milestones
    if (streakDays == 7) {
      xp += 25;
      disciplinePoints += 5;
    } else if (streakDays == 30) {
      xp += 75;
      disciplinePoints += 15;
    } else if (streakDays == 90) {
      xp += 150;
      disciplinePoints += 30;
    } else if (streakDays == 180) {
      xp += 250;
      disciplinePoints += 50;
    } else if (streakDays == 365) {
      xp += 500;
      disciplinePoints += 100;
    }

    return XPReward(
      xp: xp,
      attributePoints: {AttributeType.discipline: disciplinePoints},
    );
  }

  /// Calcula XP de presença em luta
  static XPReward calculateFightPresenceXP({
    required bool attended,
    required bool hadSparring,
    required bool wonSparring,
  }) {
    int xp = 0;
    Map<AttributeType, int> attributePoints = {};

    if (attended) {
      xp += 15;
      attributePoints[AttributeType.technique] = 4;
      attributePoints[AttributeType.discipline] = 1;
    }

    if (hadSparring) {
      xp += 50;
      attributePoints[AttributeType.technique] =
        (attributePoints[AttributeType.technique] ?? 0) + 10;
    }

    if (wonSparring) {
      xp += 100;
      attributePoints[AttributeType.technique] =
        (attributePoints[AttributeType.technique] ?? 0) + 20;
    }

    return XPReward(xp: xp, attributePoints: attributePoints);
  }

  /// Aplica multiplicador de streak ao XP
  static int applyStreakMultiplier(int baseXP, PlayerEntity player) {
    return (baseXP * player.streakMultiplier).round();
  }

  /// Verifica se deve subir de rank
  static HunterRank? checkRankUp(int totalXP, HunterRank currentRank) {
    if (currentRank == HunterRank.monarch) return null;

    final thresholds = {
      HunterRank.rankE: 3000,
      HunterRank.rankD: 6500,
      HunterRank.rankC: 11000,
      HunterRank.rankB: 16500,
      HunterRank.rankA: 23000,
      HunterRank.rankS: 29500,
      HunterRank.national: 36500,
    };

    HunterRank? newRank;
    for (var entry in thresholds.entries) {
      if (totalXP >= entry.value && entry.key.index > currentRank.index) {
        newRank = HunterRank.values[currentRank.index + 1];
      }
    }

    return newRank;
  }
}

class XPReward {
  final int xp;
  final Map<AttributeType, int> attributePoints;

  const XPReward({
    required this.xp,
    required this.attributePoints,
  });

  XPReward operator +(XPReward other) {
    final combinedPoints = Map<AttributeType, int>.from(attributePoints);
    other.attributePoints.forEach((key, value) {
      combinedPoints[key] = (combinedPoints[key] ?? 0) + value;
    });
    return XPReward(
      xp: xp + other.xp,
      attributePoints: combinedPoints,
    );
  }
}
```

---

## 📄 Parser de Plano Markdown

### Novo Arquivo: `lib/features/plan/data/parser/markdown_plan_parser.dart`

```dart
import '../../domain/entity/plan_entity.dart';
import '../../../arise/domain/entity/attribute_entity.dart';

class MarkdownPlanParser {
  /// Faz o parse de um arquivo markdown de plano
  static PlanEntity parse(String markdown) {
    final lines = markdown.split('\n');

    PersonalInfo? personalInfo;
    Map<int, WorkoutDayEntity> weeklyWorkouts = {};
    List<MealPlanEntity> dailyMeals = [];
    List<String> weeklyGoals = [];

    String? currentSection;
    String? currentDay;
    List<String> currentMealFoods = [];
    String? currentMealType;
    String? currentMealTime;

    for (var line in lines) {
      line = line.trim();

      // Detectar seções principais
      if (line.startsWith('## ')) {
        currentSection = line.substring(3).trim().toLowerCase();
        continue;
      }

      // Parse de informações pessoais
      if (currentSection?.contains('informações pessoais') ?? false) {
        personalInfo = _parsePersonalInfo(personalInfo, line);
      }

      // Parse de treino semanal
      if (currentSection?.contains('plano de treino') ?? false) {
        if (line.startsWith('### ')) {
          currentDay = line.substring(4).trim().toLowerCase();
        } else if (currentDay != null) {
          final workout = _parseWorkoutLine(line, currentDay, weeklyWorkouts);
          if (workout != null) {
            weeklyWorkouts[workout.dayOfWeek] = workout;
          }
        }
      }

      // Parse de dieta
      if (currentSection?.contains('plano de dieta') ?? false) {
        if (line.startsWith('### ')) {
          // Salvar refeição anterior
          if (currentMealType != null && currentMealFoods.isNotEmpty) {
            dailyMeals.add(MealPlanEntity(
              mealType: currentMealType!,
              time: currentMealTime ?? '',
              foods: List.from(currentMealFoods),
            ));
          }

          // Nova refeição
          final match = RegExp(r'(.+?)\s*\((\d{2}:\d{2})\)').firstMatch(line.substring(4));
          if (match != null) {
            currentMealType = match.group(1)?.trim();
            currentMealTime = match.group(2);
            currentMealFoods = [];
          }
        } else if (line.startsWith('- ') && currentMealType != null) {
          currentMealFoods.add(line.substring(2).trim());
        }
      }

      // Parse de metas semanais
      if (currentSection?.contains('metas semanais') ?? false) {
        if (line.startsWith('- [ ]') || line.startsWith('- [x]')) {
          weeklyGoals.add(line.substring(6).trim());
        }
      }
    }

    // Adicionar última refeição
    if (currentMealType != null && currentMealFoods.isNotEmpty) {
      dailyMeals.add(MealPlanEntity(
        mealType: currentMealType!,
        time: currentMealTime ?? '',
        foods: List.from(currentMealFoods),
      ));
    }

    return PlanEntity(
      id: DateTime.now().millisecondsSinceEpoch.toString(),
      rawMarkdown: markdown,
      personalInfo: personalInfo ?? const PersonalInfo(
        currentWeight: 0,
        targetWeight: 0,
        objective: '',
      ),
      weeklyWorkouts: weeklyWorkouts,
      dailyMeals: dailyMeals,
      weeklyGoals: weeklyGoals,
      createdAt: DateTime.now(),
    );
  }

  static PersonalInfo? _parsePersonalInfo(PersonalInfo? current, String line) {
    double currentWeight = current?.currentWeight ?? 0;
    double targetWeight = current?.targetWeight ?? 0;
    String objective = current?.objective ?? '';

    if (line.contains('Peso atual:')) {
      final match = RegExp(r'(\d+(?:\.\d+)?)\s*kg').firstMatch(line);
      if (match != null) {
        currentWeight = double.parse(match.group(1)!);
      }
    } else if (line.contains('Peso meta:')) {
      final match = RegExp(r'(\d+(?:\.\d+)?)\s*kg').firstMatch(line);
      if (match != null) {
        targetWeight = double.parse(match.group(1)!);
      }
    } else if (line.contains('Objetivo:')) {
      objective = line.split(':').last.trim();
    }

    return PersonalInfo(
      currentWeight: currentWeight,
      targetWeight: targetWeight,
      objective: objective,
    );
  }

  static WorkoutDayEntity? _parseWorkoutLine(
    String line,
    String dayName,
    Map<int, WorkoutDayEntity> existing,
  ) {
    final dayOfWeek = _getDayOfWeek(dayName);
    if (dayOfWeek == null) return null;

    final current = existing[dayOfWeek];
    String workoutType = current?.workoutType ?? '';
    String description = current?.description ?? '';
    int duration = current?.durationMinutes ?? 0;
    String? location = current?.location;
    AttributeType attribute = current?.primaryAttribute ?? AttributeType.strength;

    if (line.contains('Tipo:')) {
      workoutType = line.split(':').last.trim();
      attribute = _inferAttribute(workoutType);
    } else if (line.contains('Duração:')) {
      final match = RegExp(r'(\d+)\s*min').firstMatch(line);
      if (match != null) {
        duration = int.parse(match.group(1)!);
      }
    } else if (line.contains('Local:')) {
      location = line.split(':').last.trim();
    }

    if (workoutType.isEmpty) return null;

    return WorkoutDayEntity(
      dayOfWeek: dayOfWeek,
      workoutType: workoutType,
      description: description,
      durationMinutes: duration,
      location: location,
      primaryAttribute: attribute,
    );
  }

  static int? _getDayOfWeek(String dayName) {
    final days = {
      'segunda': 1, 'segunda-feira': 1,
      'terça': 2, 'terça-feira': 2,
      'quarta': 3, 'quarta-feira': 3,
      'quinta': 4, 'quinta-feira': 4,
      'sexta': 5, 'sexta-feira': 5,
      'sábado': 6,
      'domingo': 7,
    };
    return days[dayName.toLowerCase()];
  }

  static AttributeType _inferAttribute(String workoutType) {
    final type = workoutType.toLowerCase();

    if (type.contains('musculação') || type.contains('força')) {
      return AttributeType.strength;
    } else if (type.contains('boxe') || type.contains('luta') ||
               type.contains('jiu') || type.contains('muay')) {
      return AttributeType.technique;
    } else if (type.contains('corrida') || type.contains('cardio') ||
               type.contains('bike') || type.contains('mobilidade')) {
      return AttributeType.agility;
    } else if (type.contains('descanso')) {
      return AttributeType.resistance;
    }

    return AttributeType.strength;
  }
}
```

---

## 🔄 Alterações nos BLoCs Existentes

### Modificar: `lib/features/home/presentation/bloc/home_bloc.dart`

```dart
// ADICIONAR imports
import '../../../arise/domain/entity/player_entity.dart';
import '../../../arise/domain/repository/arise_repository.dart';

// ADICIONAR ao HomeState
class HomeState extends Equatable {
  // Campos existentes...
  final List<IntakeEntity> intakeList;
  final List<UserActivityEntity> activityList;

  // NOVOS CAMPOS
  final PlayerEntity? player;
  final List<MissionEntity> dailyMissions;
  final int todayXPEarned;
  final bool hasCompletedDailyGoals;

  const HomeState({
    // existentes...
    this.player,
    this.dailyMissions = const [],
    this.todayXPEarned = 0,
    this.hasCompletedDailyGoals = false,
  });
}

// ADICIONAR novos eventos
abstract class HomeEvent extends Equatable {}

class LoadPlayerDataEvent extends HomeEvent {
  @override
  List<Object> get props => [];
}

class CompleteWorkoutEvent extends HomeEvent {
  final bool asPlanned;
  final int durationMinutes;
  final bool isPersonalRecord;

  CompleteWorkoutEvent({
    required this.asPlanned,
    required this.durationMinutes,
    this.isPersonalRecord = false,
  });

  @override
  List<Object> get props => [asPlanned, durationMinutes, isPersonalRecord];
}

class LogMealAdherenceEvent extends HomeEvent {
  final double adherencePercentage;

  LogMealAdherenceEvent({required this.adherencePercentage});

  @override
  List<Object> get props => [adherencePercentage];
}
```

---

## 📱 Alterações na Navegação

### Modificar: `lib/core/presentation/main_screen.dart`

```dart
// SUBSTITUIR navegação de 3 para 5 tabs

class MainScreen extends StatefulWidget {
  // ...
}

class _MainScreenState extends State<MainScreen> {
  int _selectedIndex = 0;

  // ATUALIZAR lista de páginas
  static const List<Widget> _pages = [
    HunterHomePage(),    // NOVO - substituir HomePage
    AttributesPage(),    // NOVO - Tela de Stats
    PlanPage(),          // NOVO - Plano do dia
    AchievementsPage(),  // NOVO - Conquistas
    ProfilePage(),       // Manter existente
  ];

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: _pages[_selectedIndex],
      bottomNavigationBar: BottomNavigationBar(
        type: BottomNavigationBarType.fixed,
        currentIndex: _selectedIndex,
        onTap: (index) => setState(() => _selectedIndex = index),
        items: const [
          BottomNavigationBarItem(
            icon: Icon(Icons.home),
            label: 'Home',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.radar),     // Ícone de radar
            label: 'Stats',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.add_circle_outline),
            label: 'Plano',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.emoji_events),
            label: 'Ranks',
          ),
          BottomNavigationBarItem(
            icon: Icon(Icons.person),
            label: 'Perfil',
          ),
        ],
      ),
    );
  }
}
```

---

## 📦 Dependências a Adicionar

### Modificar: `pubspec.yaml`

```yaml
dependencies:
  flutter:
    sdk: flutter

  # Dependências existentes...
  flutter_bloc: ^8.1.6
  hive: ^2.2.3
  hive_flutter: ^1.1.0

  # NOVAS DEPENDÊNCIAS
  fl_chart: ^0.68.0          # Para radar chart (alternativa ao Victory)
  lottie: ^3.1.0             # Animações complexas (level up, etc)
  confetti: ^0.7.0           # Efeitos de celebração
  animated_text_kit: ^4.2.2  # Textos animados
  flutter_glow: ^0.3.0       # Efeitos de glow
  shimmer: ^3.0.0            # Loading effects
  audioplayers: ^6.0.0       # Sons de power-up
  file_picker: ^8.0.0        # Upload de plano MD
  flutter_markdown: ^0.7.1   # Renderização de markdown
  path_provider: ^2.1.2      # Acesso ao sistema de arquivos

dev_dependencies:
  # Existentes...
  build_runner: ^2.4.12
  hive_generator: ^2.0.1

  # Manter outros...
```

---

## 🎬 Animações Especiais

### Novo Arquivo: `lib/core/styles/arise_animations.dart`

```dart
import 'package:flutter/material.dart';
import 'arise_colors.dart';

/// Animação de "ARISE" / Level Up
class LevelUpAnimation extends StatefulWidget {
  final int newLevel;
  final VoidCallback onComplete;

  const LevelUpAnimation({
    super.key,
    required this.newLevel,
    required this.onComplete,
  });

  @override
  State<LevelUpAnimation> createState() => _LevelUpAnimationState();
}

class _LevelUpAnimationState extends State<LevelUpAnimation>
    with TickerProviderStateMixin {
  late AnimationController _controller;
  late Animation<double> _scaleAnimation;
  late Animation<double> _glowAnimation;
  late Animation<double> _fadeAnimation;

  @override
  void initState() {
    super.initState();
    _controller = AnimationController(
      duration: const Duration(milliseconds: 2000),
      vsync: this,
    );

    _scaleAnimation = Tween<double>(begin: 0.0, end: 1.0).animate(
      CurvedAnimation(
        parent: _controller,
        curve: const Interval(0.0, 0.5, curve: Curves.elasticOut),
      ),
    );

    _glowAnimation = Tween<double>(begin: 0.0, end: 1.0).animate(
      CurvedAnimation(
        parent: _controller,
        curve: const Interval(0.3, 0.7, curve: Curves.easeInOut),
      ),
    );

    _fadeAnimation = Tween<double>(begin: 1.0, end: 0.0).animate(
      CurvedAnimation(
        parent: _controller,
        curve: const Interval(0.8, 1.0, curve: Curves.easeOut),
      ),
    );

    _controller.forward().then((_) => widget.onComplete());
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return AnimatedBuilder(
      animation: _controller,
      builder: (context, child) {
        return Container(
          color: Colors.black.withOpacity(0.9 * _fadeAnimation.value),
          child: Center(
            child: Transform.scale(
              scale: _scaleAnimation.value,
              child: Container(
                padding: const EdgeInsets.all(32),
                decoration: BoxDecoration(
                  borderRadius: BorderRadius.circular(20),
                  boxShadow: [
                    BoxShadow(
                      color: AriseColors.accentGlow
                          .withOpacity(0.5 * _glowAnimation.value),
                      blurRadius: 50 * _glowAnimation.value,
                      spreadRadius: 10 * _glowAnimation.value,
                    ),
                  ],
                ),
                child: Column(
                  mainAxisSize: MainAxisSize.min,
                  children: [
                    Text(
                      'LEVEL UP',
                      style: TextStyle(
                        fontFamily: 'Rajdhani',
                        fontSize: 48,
                        fontWeight: FontWeight.bold,
                        color: AriseColors.accentGlow,
                        shadows: [
                          Shadow(
                            color: AriseColors.accentCyan,
                            blurRadius: 20 * _glowAnimation.value,
                          ),
                        ],
                      ),
                    ),
                    const SizedBox(height: 16),
                    Text(
                      'Nv. ${widget.newLevel}',
                      style: TextStyle(
                        fontFamily: 'RobotoMono',
                        fontSize: 72,
                        fontWeight: FontWeight.bold,
                        color: AriseColors.textPrimary,
                        shadows: [
                          Shadow(
                            color: AriseColors.accentPrimary,
                            blurRadius: 30 * _glowAnimation.value,
                          ),
                        ],
                      ),
                    ),
                  ],
                ),
              ),
            ),
          ),
        );
      },
    );
  }
}

/// Widget de glow effect para cards
class GlowContainer extends StatelessWidget {
  final Widget child;
  final Color glowColor;
  final double glowIntensity;

  const GlowContainer({
    super.key,
    required this.child,
    this.glowColor = AriseColors.accentPrimary,
    this.glowIntensity = 0.3,
  });

  @override
  Widget build(BuildContext context) {
    return Container(
      decoration: BoxDecoration(
        borderRadius: BorderRadius.circular(16),
        border: Border.all(
          color: glowColor.withOpacity(glowIntensity),
          width: 1,
        ),
        boxShadow: [
          BoxShadow(
            color: glowColor.withOpacity(glowIntensity * 0.5),
            blurRadius: 20,
            spreadRadius: 0,
          ),
          BoxShadow(
            color: glowColor.withOpacity(glowIntensity * 0.3),
            blurRadius: 40,
            spreadRadius: 0,
          ),
        ],
      ),
      child: child,
    );
  }
}
```

---

## 🔧 Alterações no Locator (Dependency Injection)

### Modificar: `lib/core/utils/locator.dart`

```dart
import 'package:get_it/get_it.dart';

// ADICIONAR imports dos novos repositórios e use cases
import '../../features/arise/data/repository/arise_repository_impl.dart';
import '../../features/arise/domain/repository/arise_repository.dart';
import '../../features/arise/domain/usecase/calculate_xp_usecase.dart';
import '../../features/arise/domain/usecase/check_rank_up_usecase.dart';
import '../../features/arise/domain/usecase/update_attributes_usecase.dart';
import '../../features/plan/data/repository/plan_repository_impl.dart';
import '../../features/plan/domain/usecase/parse_plan_usecase.dart';

final sl = GetIt.instance;

Future<void> initLocator() async {
  // Registros existentes...

  // ═══════════════════════════════════════════════════
  // NOVOS REGISTROS - ARISE
  // ═══════════════════════════════════════════════════

  // Data Sources
  sl.registerLazySingleton<AriseLocalDataSource>(
    () => AriseLocalDataSourceImpl(
      playerBox: sl(),
      titlesBox: sl(),
      missionsBox: sl(),
    ),
  );

  sl.registerLazySingleton<PlanLocalDataSource>(
    () => PlanLocalDataSourceImpl(planBox: sl()),
  );

  // Repositories
  sl.registerLazySingleton<AriseRepository>(
    () => AriseRepositoryImpl(dataSource: sl()),
  );

  sl.registerLazySingleton<PlanRepository>(
    () => PlanRepositoryImpl(dataSource: sl()),
  );

  // Use Cases
  sl.registerLazySingleton(() => CalculateXPUseCase());
  sl.registerLazySingleton(() => CheckRankUpUseCase(repository: sl()));
  sl.registerLazySingleton(() => UpdateAttributesUseCase(repository: sl()));
  sl.registerLazySingleton(() => ParsePlanUseCase());
  sl.registerLazySingleton(() => CheckTitleUnlockUseCase(repository: sl()));

  // BLoCs
  sl.registerFactory(() => PlayerBloc(
    ariseRepository: sl(),
    calculateXPUseCase: sl(),
    checkRankUpUseCase: sl(),
    updateAttributesUseCase: sl(),
  ));

  sl.registerFactory(() => MissionsBloc(ariseRepository: sl()));
  sl.registerFactory(() => AchievementsBloc(ariseRepository: sl()));
  sl.registerFactory(() => PlanBloc(planRepository: sl(), parsePlanUseCase: sl()));
  sl.registerFactory(() => AttributesBloc(ariseRepository: sl()));
  sl.registerFactory(() => HunterHomeBloc(
    ariseRepository: sl(),
    planRepository: sl(),
  ));
}
```

---

## 📋 Resumo das Alterações

### Arquivos a CRIAR (Novos)

| Caminho | Descrição |
|---------|-----------|
| `lib/features/arise/` | Toda a estrutura do sistema ARISE |
| `lib/features/hunter_home/` | Nova tela Home do Hunter |
| `lib/features/attributes/` | Tela de Atributos com Radar Chart |
| `lib/features/plan/` | Sistema de Plano Personalizado |
| `lib/features/achievements/` | Sistema de Conquistas |
| `lib/features/dungeons/` | Sistema de Dungeons |
| `lib/core/styles/arise_colors.dart` | Paleta de cores Solo Leveling |
| `lib/core/styles/arise_theme.dart` | Tema visual ARISE |
| `lib/core/styles/arise_animations.dart` | Animações especiais |
| `lib/core/utils/xp_calculator.dart` | Calculador de XP |

### Arquivos a MODIFICAR (Existentes)

| Arquivo | Alteração |
|---------|-----------|
| `lib/core/utils/hive_db_provider.dart` | Adicionar novos boxes Hive |
| `lib/core/utils/locator.dart` | Registrar novos serviços |
| `lib/core/presentation/main_screen.dart` | Alterar navegação para 5 tabs |
| `lib/features/home/presentation/bloc/home_bloc.dart` | Integrar sistema de XP |
| `pubspec.yaml` | Adicionar novas dependências |

### Arquivos a REMOVER/SUBSTITUIR

| Arquivo | Ação |
|---------|------|
| `lib/features/home/presentation/home_page.dart` | Substituir por `hunter_home_page.dart` |
| `lib/core/styles/color_schemes.dart` | Manter para fallback, mas usar `arise_colors.dart` |

---

## ⏱️ Ordem de Implementação Sugerida

1. **Fase 1 - Fundação**
   - Criar modelos de dados (entities e DBOs)
   - Configurar Hive boxes
   - Implementar `xp_calculator.dart`

2. **Fase 2 - Core ARISE**
   - Implementar repositório ARISE
   - Criar use cases básicos
   - Implementar `PlayerBloc`

3. **Fase 3 - UI Base**
   - Aplicar novo tema e cores
   - Criar `RadarChartWidget`
   - Implementar `HunterHomePage`

4. **Fase 4 - Sistema de Plano**
   - Implementar parser de Markdown
   - Criar tela de upload/edição
   - Integrar com cálculo de adesão

5. **Fase 5 - Gamificação**
   - Sistema de missões diárias/semanais
   - Sistema de títulos e conquistas
   - Animações de level up

6. **Fase 6 - Dungeons e Polish**
   - Sistema de dungeons
   - Refinamento de animações
   - Testes e ajustes de balanceamento
