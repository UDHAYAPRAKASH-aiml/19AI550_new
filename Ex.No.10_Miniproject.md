# Ex.No: 10  Implementation of 3D Real-Time Strategy Game (NeuroFront) using AI in Unity
### DATE:  09/12/26
### REGISTER NUMBER : 212224240177
### AIM:
To develop a 3D Real-Time Strategy (RTS) game in Unity with a three-layer AI opponent
(Finite State Machine + Utility AI + Adaptive Counter-Learning) and real-time economy,
building, combat, fog of war and minimap systems.

### Algorithm:
```
1. Create a new Unity 6 (6000.6.5f1) 3D project with the Universal Render Pipeline (URP).
2. Build the world:
   - MapGenerator: procedural 64x64 terrain using seeded Perlin noise (grass, water, rock, forest).
   - NavMeshSurface runtime bake + SpatialGrid for O(1) neighbour queries.
   - FogOfWar: dynamic vision grid updated from unit sight radius.
3. Implement the core systems:
   - GameManager + EventBus for game flow and decoupled events.
   - EconomySystem: Gold, Wood, Food and Population with passive income and upkeeps.
   - SelectionSystem: single click + drag box selection.
   - BuildSystem: ghost preview, grid snapping and placement validation.
   - CombatSystem: physical vs piercing damage with armour reduction.
4. Create the entities:
   - Units: Worker (gather/build), Soldier (melee), Archer (piercing), Tank (siege armour).
   - Buildings: TownHall, Barracks, Farm, House, Tower, Storage.
   - ResourceNode (gold mine / wood tree), Commander (player command layer).
5. Implement the three-layer AI opponent:
   Layer 1 - Macro FSM: EarlyEconomy -> Expansion -> BuildArmy -> Attack -> Defend -> Retreat.
   Layer 2 - UtilityScorer: scores Gather, Build, Train, Attack, Defend and Scout every
             reaction tick and returns the highest utility action.
   Layer 3 - AIMemory + AdaptiveLearner: records the player's army composition in
             ai_memory.json and trains counters (Archers vs Tanks, Soldiers vs Archers,
             Tanks vs Soldiers).
6. Log every AI decision (state, action, score) to ai_decisions.log for verification.
7. Build the HUD, minimap, build menu, pause menu and result screen.
8. Play the Game scene, verify economy growth, army production and attack waves.
```

### Program:

**1. AIController.cs  (three-layer AI brain)**

```csharp
using System.Collections.Generic;
using UnityEngine;
using NeuroFront.Data;
using NeuroFront.Entities;
using NeuroFront.Systems;
using NeuroFront.World;
using NeuroFront.AI.States;

namespace NeuroFront.AI
{
    public enum AIDifficulty
    {
        Easy,
        Medium,
        Hard,
        Adaptive
    }

    public class AIController : MonoBehaviour
    {
        [Header("Settings")]
        [SerializeField] private int teamId = 1;
        [SerializeField] private AIDifficulty difficulty = AIDifficulty.Easy;
        [SerializeField] private BalanceConfig balanceConfig;

        [Header("Building Data References")]
        [SerializeField] private BuildingData townHallData;
        [SerializeField] private BuildingData barracksData;
        [SerializeField] private BuildingData houseData;
        [SerializeField] private BuildingData farmData;

        [Header("Unit Data References")]
        [SerializeField] private UnitData workerData;
        [SerializeField] private UnitData soldierData;
        [SerializeField] private UnitData archerData;
        [SerializeField] private UnitData tankData;

        // Three-Layer AI Components
        private AIStateMachine stateMachine;
        private UtilityScorer utilityScorer;
        private AIMemory aiMemory;
        private AdaptiveLearner adaptiveLearner;
        private DecisionLogger decisionLogger;

        private float decisionTimer = 0f;
        private float reactionDelay = 0.5f;

        // Faction tracking
        private readonly List<Unit> aiUnits = new List<Unit>();
        private readonly List<Building> aiBuildings = new List<Building>();
        private Building townHall;
        private Building barracks;
        private Vector3 knownEnemyBasePos = Vector3.zero;
        private bool hasFoundEnemyBase = false;

        public DecisionLogger DecisionLogger => decisionLogger;
        public AIMemory Memory => aiMemory;
        public int TeamId => teamId;
        public bool HasBarracks => barracks != null && !barracks.IsDead;
        public bool HasFoundEnemyBase => hasFoundEnemyBase;
        public Vector3 KnownEnemyBasePos => knownEnemyBasePos;

        public int CurrentGold => EconomySystem.Instance != null ? EconomySystem.Instance.GetEconomy(teamId).gold : 0;
        public int CurrentWood => EconomySystem.Instance != null ? EconomySystem.Instance.GetEconomy(teamId).wood : 0;
        public int CurrentPopulation => EconomySystem.Instance != null ? EconomySystem.Instance.GetEconomy(teamId).currentPopulation : 0;
        public int PopulationCapacity => EconomySystem.Instance != null ? EconomySystem.Instance.GetEconomy(teamId).maxPopulation : 10;

        public int WorkerCount
        {
            get
            {
                int count = 0;
                foreach (var u in aiUnits)
                {
                    if (u != null && !u.IsDead && u.Data != null && u.Data.Type == UnitType.Worker) count++;
                }
                return count;
            }
        }

        public int CombatUnitCount
        {
            get
            {
                int count = 0;
                foreach (var u in aiUnits)
                {
                    if (u != null && !u.IsDead && u.Data != null && u.Data.Type != UnitType.Worker) count++;
                }
                return count;
            }
        }

        private void Awake()
        {
            // Initialize 3-layer architecture
            aiMemory = new AIMemory();
            adaptiveLearner = new AdaptiveLearner(aiMemory);
            decisionLogger = new DecisionLogger();
            utilityScorer = new UtilityScorer(balanceConfig);
            stateMachine = new AIStateMachine(this);

            ConfigureDifficulty();
        }

        private void Start()
        {
            stateMachine.ChangeState(new EarlyEconomyState());
        }

        private void ConfigureDifficulty()
        {
            if (balanceConfig == null) return;
            switch (difficulty)
            {
                case AIDifficulty.Easy:
                    reactionDelay = balanceConfig.EasyReactionDelay;
                    break;
                case AIDifficulty.Medium:
                    reactionDelay = balanceConfig.MediumReactionDelay;
                    break;
                case AIDifficulty.Hard:
                    reactionDelay = balanceConfig.HardReactionDelay;
                    break;
                case AIDifficulty.Adaptive:
                    reactionDelay = balanceConfig.AdaptiveReactionDelay;
                    break;
            }
        }

        private void Update()
        {
            RefreshEntities();

            decisionTimer += Time.deltaTime;
            if (decisionTimer >= reactionDelay)
            {
                decisionTimer = 0f;

                // Layer 2: Utility evaluation
                var bestAction = utilityScorer.EvaluateBestAction(this);
                decisionLogger.Log(stateMachine.CurrentState.StateName, $"Evaluated Best Action: {bestAction.actionType}", bestAction.score);

                // Layer 1: FSM tick
                stateMachine.Tick();
            }
        }

        public void ChangeState(States.IAIState newState)
        {
            stateMachine.ChangeState(newState);
        }

        private void RefreshEntities()
        {
            aiUnits.Clear();
            aiBuildings.Clear();

            Unit[] allUnits = Object.FindObjectsByType<Unit>();
            foreach (var u in allUnits)
            {
                if (u != null && !u.IsDead && u.TeamId == teamId)
                {
                    aiUnits.Add(u);
                }
            }

            Building[] allBuildings = Object.FindObjectsByType<Building>();
            foreach (var b in allBuildings)
            {
                if (b != null && !b.IsDead && b.TeamId == teamId)
                {
                    aiBuildings.Add(b);
                    if (b.Data != null)
                    {
                        if (b.Data.Type == BuildingType.TownHall) townHall = b;
                        if (b.Data.Type == BuildingType.Barracks) barracks = b;
                    }
                }
            }
        }

        #region Actions & Execution

        public void AssignIdleWorkers()
        {
            ResourceNode[] nodes = Object.FindObjectsByType<ResourceNode>();
            if (nodes.Length == 0) return;

            foreach (var u in aiUnits)
            {
                if (u != null && !u.IsDead && u.Data != null && u.Data.Type == UnitType.Worker)
                {
                    if (u.State == UnitState.Idle)
                    {
                        // Assign to closest resource
                        ResourceNode bestNode = null;
                        float bestDist = float.MaxValue;
                        foreach (var n in nodes)
                        {
                            if (n != null && !n.IsDepleted)
                            {
                                float d = Vector3.Distance(u.transform.position, n.transform.position);
                                if (d < bestDist)
                                {
                                    bestDist = d;
                                    bestNode = n;
                                }
                            }
                        }

                        if (bestNode != null)
                        {
                            u.CommandGather(bestNode);
                        }
                    }
                }
            }
        }

        public void TryTrainWorker()
        {
            if (townHall == null || townHall.IsDead || workerData == null) return;
            var queue = townHall.GetComponent<ProductionQueue>();
            if (queue == null) queue = townHall.gameObject.AddComponent<ProductionQueue>();
            queue.EnqueueUnit(workerData);
        }

        public void TryBuildHouse()
        {
            if (townHall == null || houseData == null || BuildSystem.Instance == null) return;
            Vector3 buildPos = townHall.transform.position + new Vector3(Random.Range(-8, 8), 0, Random.Range(-8, 8));
            BuildSystem.Instance.PlaceBuilding(buildPos, houseData, teamId);
        }

        public void TryBuildBarracks()
        {
            if (townHall == null || barracksData == null || BuildSystem.Instance == null) return;
            Vector3 buildPos = townHall.transform.position + new Vector3(Random.Range(5, 10), 0, Random.Range(5, 10));
            var bld = BuildSystem.Instance.PlaceBuilding(buildPos, barracksData, teamId);
            if (bld != null) barracks = bld;
        }

        public void TrainAdaptiveCombatUnit()
        {
            if (barracks == null || barracks.IsDead) return;
            var queue = barracks.GetComponent<ProductionQueue>();
            if (queue == null) queue = barracks.gameObject.AddComponent<ProductionQueue>();

            // Layer 3: Adaptive counter choice
            UnitType recommended = adaptiveLearner.GetRecommendedCounterUnit();
            UnitData toTrain = soldierData;

            if (recommended == UnitType.Archer && archerData != null) toTrain = archerData;
            else if (recommended == UnitType.Tank && tankData != null) toTrain = tankData;

            if (toTrain != null)
            {
                queue.EnqueueUnit(toTrain);
            }
        }

        public void SendScout()
        {
            // Pick an idle worker or combat unit to scout center and opposite quadrant
            Unit scout = null;
            foreach (var u in aiUnits)
            {
                if (u != null && !u.IsDead && u.State == UnitState.Idle)
                {
                    scout = u;
                    break;
                }
            }

            if (scout != null)
            {
                Vector3 targetArea = new Vector3(8f, 0.5f, 8f); // Likely player spawn
                scout.CommandMove(targetArea);

                // Check if enemy building in sight
                Collider[] hits = Physics.OverlapSphere(scout.transform.position, scout.SightRadius);
                foreach (var h in hits)
                {
                    Building b = h.GetComponentInParent<Building>();
                    if (b != null && b.TeamId == 0)
                    {
                        knownEnemyBasePos = b.transform.position;
                        hasFoundEnemyBase = true;
                        break;
                    }
                }
            }
        }

        public bool IsBaseUnderAttack()
        {
            if (townHall == null) return false;
            Collider[] hits = Physics.OverlapSphere(townHall.transform.position, 18f);
            foreach (var h in hits)
            {
                Unit u = h.GetComponentInParent<Unit>();
                if (u != null && u.TeamId == 0 && !u.IsDead) return true;
            }
            return false;
        }

        public void RecallUnitsToDefend()
        {
            if (townHall == null) return;
            foreach (var u in aiUnits)
            {
                if (u != null && !u.IsDead && u.Data != null && u.Data.Type != UnitType.Worker)
                {
                    u.CommandMove(townHall.transform.position + new Vector3(Random.Range(-3, 3), 0, Random.Range(-3, 3)));
                }
            }
        }

        public void DirectDefenseForces()
        {
            if (townHall == null) return;
            Collider[] hits = Physics.OverlapSphere(townHall.transform.position, 22f);
            IDamageable intruder = null;
            foreach (var h in hits)
            {
                var d = h.GetComponentInParent<IDamageable>();
                if (d != null && d.TeamId == 0 && !d.IsDead)
                {
                    intruder = d;
                    break;
                }
            }

            if (intruder != null)
            {
                foreach (var u in aiUnits)
                {
                    if (u != null && !u.IsDead && u.Data != null && u.Data.Type != UnitType.Worker)
                    {
                        u.CommandAttack(intruder);
                    }
                }
            }
        }

        public void LaunchAttackWave()
        {
            UpdateFogOfWarVision();
            Vector3 target = hasFoundEnemyBase ? knownEnemyBasePos : new Vector3(32f, 0.5f, 32f);
            foreach (var u in aiUnits)
            {
                if (u != null && !u.IsDead && u.Data != null && u.Data.Type != UnitType.Worker)
                {
                    u.CommandMove(target);
                }
            }
        }

        public void UpdateAttackWave()
        {
            UpdateFogOfWarVision();
            Vector3 target = hasFoundEnemyBase ? knownEnemyBasePos : new Vector3(16f, 0.5f, 16f);
            foreach (var u in aiUnits)
            {
                if (u != null && !u.IsDead && u.Data != null && u.Data.Type != UnitType.Worker && u.State == UnitState.Idle)
                {
                    u.CommandMove(target + new Vector3(Random.Range(-2, 2), 0, Random.Range(-2, 2)));
                }
            }
        }

        private void UpdateFogOfWarVision()
        {
            foreach (var u in aiUnits)
            {
                if (u == null || u.IsDead) continue;
                Collider[] hits = Physics.OverlapSphere(u.transform.position, u.SightRadius);
                foreach (var h in hits)
                {
                    Building b = h.GetComponentInParent<Building>();
                    if (b != null && b.TeamId == 0 && !b.IsDead)
                    {
                        knownEnemyBasePos = b.transform.position;
                        hasFoundEnemyBase = true;
                        return;
                    }
                }
            }
        }

        #endregion
    }
}
```

**2. UtilityScorer.cs  (Layer 2 - utility based decision making)**

```csharp
using UnityEngine;
using NeuroFront.Data;

namespace NeuroFront.AI
{
    public enum AIActionType
    {
        Gather,
        Build,
        Train,
        Attack,
        Defend,
        Scout
    }

    public struct ScoredAction
    {
        public AIActionType actionType;
        public float score;

        public ScoredAction(AIActionType type, float val)
        {
            actionType = type;
            score = val;
        }
    }

    public class UtilityScorer
    {
        private readonly BalanceConfig config;

        public UtilityScorer(BalanceConfig balanceConfig)
        {
            config = balanceConfig;
        }

        public ScoredAction EvaluateBestAction(AIController ai)
        {
            float gatherScore = ScoreGather(ai);
            float buildScore = ScoreBuild(ai);
            float trainScore = ScoreTrain(ai);
            float attackScore = ScoreAttack(ai);
            float defendScore = ScoreDefend(ai);
            float scoutScore = ScoreScout(ai);

            ScoredAction best = new ScoredAction(AIActionType.Gather, gatherScore);

            if (buildScore > best.score) best = new ScoredAction(AIActionType.Build, buildScore);
            if (trainScore > best.score) best = new ScoredAction(AIActionType.Train, trainScore);
            if (attackScore > best.score) best = new ScoredAction(AIActionType.Attack, attackScore);
            if (defendScore > best.score) best = new ScoredAction(AIActionType.Defend, defendScore);
            if (scoutScore > best.score) best = new ScoredAction(AIActionType.Scout, scoutScore);

            return best;
        }

        private float ScoreGather(AIController ai)
        {
            float weight = config != null ? config.GatherWeight : 1.0f;
            float needResources = (ai.CurrentGold < 200 || ai.CurrentWood < 150) ? 1.0f : 0.4f;
            return weight * needResources;
        }

        private float ScoreBuild(AIController ai)
        {
            float weight = config != null ? config.BuildWeight : 1.2f;
            bool needsHouse = (ai.PopulationCapacity - ai.CurrentPopulation) <= 2;
            bool needsBarracks = !ai.HasBarracks && ai.CurrentGold >= 150;
            float factor = (needsHouse || needsBarracks) ? 1.0f : 0.3f;
            return weight * factor;
        }

        private float ScoreTrain(AIController ai)
        {
            float weight = config != null ? config.TrainWeight : 1.1f;
            bool canAfford = ai.CurrentGold >= 75 && ai.CurrentPopulation < ai.PopulationCapacity;
            bool needsArmy = ai.CombatUnitCount < 8;
            float factor = (canAfford && needsArmy) ? 1.0f : 0.2f;
            return weight * factor;
        }

        private float ScoreAttack(AIController ai)
        {
            float weight = config != null ? config.AttackWeight : 1.5f;
            float factor = ai.CombatUnitCount >= 6 ? 1.0f : (ai.CombatUnitCount / 6.0f);
            return weight * factor;
        }

        private float ScoreDefend(AIController ai)
        {
            float weight = config != null ? config.DefendWeight : 2.0f;
            float factor = ai.IsBaseUnderAttack() ? 1.5f : 0.0f;
            return weight * factor;
        }

        private float ScoreScout(AIController ai)
        {
            float weight = config != null ? config.ScoutWeight : 0.8f;
            float factor = !ai.HasFoundEnemyBase ? 1.0f : 0.1f;
            return weight * factor;
        }
    }
}
```

**3. AdaptiveLearner.cs  (Layer 3 - counter-unit learning)**

```csharp
using UnityEngine;
using NeuroFront.Data;

namespace NeuroFront.AI
{
    public class AdaptiveLearner
    {
        private readonly AIMemory memory;

        public AdaptiveLearner(AIMemory aiMemory)
        {
            memory = aiMemory;
        }

        public UnitType GetRecommendedCounterUnit()
        {
            var data = memory.Data;

            // Analyze enemy composition
            int tankCount = data.seenTanks;
            int archerCount = data.seenArchers;
            int soldierCount = data.seenSoldiers;

            // Counter Rules:
            // 1. Tanks are countered by Archers (Piercing damage shreds armor)
            if (tankCount > soldierCount && tankCount > archerCount)
            {
                return UnitType.Archer;
            }

            // 2. Archers are countered by Soldiers (faster, high melee DPS)
            if (archerCount > soldierCount && archerCount > tankCount)
            {
                return UnitType.Soldier;
            }

            // 3. Soldiers are countered by Tanks (Armor absorbs physical damage)
            if (soldierCount > archerCount && soldierCount > tankCount)
            {
                return UnitType.Tank;
            }

            // Default balanced mix
            float roll = Random.value;
            if (roll < 0.45f) return UnitType.Soldier;
            if (roll < 0.80f) return UnitType.Archer;
            return UnitType.Tank;
        }
    }
}
```

**4. AIMemory.cs  (Layer 3 - persistent player model)**

```csharp
using System;
using System.IO;
using UnityEngine;
using NeuroFront.Data;

namespace NeuroFront.AI
{
    [Serializable]
    public class AIMemoryData
    {
        public int seenSoldiers = 0;
        public int seenArchers = 0;
        public int seenTanks = 0;
        public int seenWorkers = 0;
        public float firstAttackTime = 0f;
        public int matchesPlayed = 0;
        public int aiWins = 0;
        public int aiLosses = 0;
        public string detectedPlayerStyle = "Balanced"; // Rush, Turtle, Balanced
    }

    public class AIMemory
    {
        private AIMemoryData data;
        private readonly string filePath;

        public AIMemoryData Data => data;

        public AIMemory()
        {
            filePath = Path.Combine(Application.persistentDataPath, "ai_memory.json");
            Load();
        }

        public void RecordEnemyUnitSeen(UnitType type)
        {
            switch (type)
            {
                case UnitType.Soldier: data.seenSoldiers++; break;
                case UnitType.Archer: data.seenArchers++; break;
                case UnitType.Tank: data.seenTanks++; break;
                case UnitType.Worker: data.seenWorkers++; break;
            }
            AnalyzePlayerStyle();
        }

        public void RecordMatchOutcome(bool aiWon, float matchDuration)
        {
            data.matchesPlayed++;
            if (aiWon) data.aiWins++;
            else data.aiLosses++;
            Save();
        }

        private void AnalyzePlayerStyle()
        {
            int combatTotal = data.seenSoldiers + data.seenArchers + data.seenTanks;
            if (combatTotal > 8 && data.firstAttackTime < 180f && data.firstAttackTime > 0f)
            {
                data.detectedPlayerStyle = "Rush";
            }
            else if (data.seenTanks > data.seenSoldiers && data.seenTanks > data.seenArchers)
            {
                data.detectedPlayerStyle = "Turtle-Heavy";
            }
            else
            {
                data.detectedPlayerStyle = "Balanced";
            }
        }

        public void Save()
        {
            try
            {
                string json = JsonUtility.ToJson(data, true);
                File.WriteAllText(filePath, json);
            }
            catch (Exception e)
            {
                Debug.LogWarning($"[AIMemory] Could not save AI memory: {e.Message}");
            }
        }

        public void Load()
        {
            try
            {
                if (File.Exists(filePath))
                {
                    string json = File.ReadAllText(filePath);
                    data = JsonUtility.FromJson<AIMemoryData>(json);
                }
            }
            catch (Exception e)
            {
                Debug.LogWarning($"[AIMemory] Could not load AI memory: {e.Message}");
            }

            if (data == null)
            {
                data = new AIMemoryData();
            }
        }
    }
}
```

**5. AIStateMachine.cs  (Layer 1 - hierarchical FSM runner)**

```csharp
using NeuroFront.AI.States;

namespace NeuroFront.AI
{
    public class AIStateMachine
    {
        private IAIState currentState;
        private readonly AIController controller;

        public IAIState CurrentState => currentState;

        public AIStateMachine(AIController aiController)
        {
            controller = aiController;
        }

        public void ChangeState(IAIState newState)
        {
            if (newState == null || newState == currentState) return;

            currentState?.Exit(controller);
            currentState = newState;
            currentState.Enter(controller);
        }

        public void Tick()
        {
            currentState?.Tick(controller);
        }
    }
}
```

**6. EarlyEconomyState.cs  (opening economy state)**

```csharp
using UnityEngine;

namespace NeuroFront.AI.States
{
    public class EarlyEconomyState : IAIState
    {
        public string StateName => "EarlyEconomy";

        public void Enter(AIController ai)
        {
            ai.DecisionLogger.Log(StateName, "Enter EarlyEconomy: Focus on worker production and basic resource gathering", 1.0f);
        }

        public void Tick(AIController ai)
        {
            // Manage workers to gather resources
            ai.AssignIdleWorkers();

            // Train workers if below target
            if (ai.WorkerCount < 6)
            {
                ai.TryTrainWorker();
            }
            else
            {
                // Transition to Expansion or BuildArmy
                if (ai.HasBarracks)
                {
                    ai.ChangeState(new BuildArmyState());
                }
                else
                {
                    ai.ChangeState(new ExpansionState());
                }
            }

            // Defend if base threatened
            if (ai.IsBaseUnderAttack())
            {
                ai.ChangeState(new DefendState());
            }
        }

        public void Exit(AIController ai)
        {
            ai.DecisionLogger.Log(StateName, "Exit EarlyEconomy", 1.0f);
        }
    }
}
```

**7. AttackState.cs  (attack wave state)**

```csharp
using UnityEngine;

namespace NeuroFront.AI.States
{
    public class AttackState : IAIState
    {
        public string StateName => "Attack";

        public void Enter(AIController ai)
        {
            ai.DecisionLogger.Log(StateName, "Enter Attack: Marching army to engage enemy positions", 1.5f);
            ai.LaunchAttackWave();
        }

        public void Tick(AIController ai)
        {
            // Maintain worker economy in background
            ai.AssignIdleWorkers();

            // Train reinforcements if resources allow
            ai.TrainAdaptiveCombatUnit();

            // Direct army towards enemy target
            ai.UpdateAttackWave();

            // If base under attack, defend overrides attack
            if (ai.IsBaseUnderAttack())
            {
                ai.ChangeState(new DefendState());
                return;
            }

            // If army wiped out or decimated (< 2 combat units), retreat
            if (ai.CombatUnitCount < 2)
            {
                ai.ChangeState(new RetreatState());
            }
        }

        public void Exit(AIController ai)
        {
            ai.DecisionLogger.Log(StateName, "Exit Attack", 1.0f);
        }
    }
}
```

> The complete project contains 50+ scripts (Core, Entities, Systems, World, UI, AI, Editor, Tests).
> The scripts above are the complete three-layer AI implementation used by the enemy commander.

### Output:

**1. Full battlefield overview** - blue player base (bottom-left) vs red AI base (top-right),
procedural 64x64 terrain with forests, water, rock and gold nodes:

<img width="1466" height="811" alt="image" src="https://github.com/user-attachments/assets/a4104e33-d1a2-4141-aa1c-930040f70e06" />


**2. Gameplay with HUD** - resources (Gold / Wood / Food / Population), NeuroFront HUD,
units around the TownHall, minimap and the action bar (BUILD / TRAIN / OVERCLOCK / RAID):

<img width="1427" height="806" alt="image" src="https://github.com/user-attachments/assets/658582ac-54d4-4a6c-9353-776ad7f433fa" />


**3. AI decision log** (`ai_decisions.log`) - every state change and utility decision is recorded:

```
[2026-12-04 03:25:55.844] [State: Expansion] [Action: Enter Expansion: Constructing Houses, Farms, and Barracks] [Score: 1.00]
[2026-12-04 03:53:11.954] [State: Expansion] [Action: Exit Expansion] [Score: 1.00]
[2026-12-04 03:53:11.956] [State: Defend] [Action: Enter Defend: Threat at base detected! Recalling all forces] [Score: 2.00]
[2026-12-04 03:53:31.532] [State: Defend] [Action: Exit Defend: Base threat cleared] [Score: 1.00]
[2026-12-04 03:53:31.533] [State: BuildArmy] [Action: Enter BuildArmy: Training combat units based on adaptive strategy] [Score: 1.00]
[2026-12-08 18:53:36.013] [State: EarlyEconomy] [Action: Enter EarlyEconomy: Focus on worker production and basic resource gathering] [Score: 1.00]
[2026-12-08 18:53:56.389] [State: EarlyEconomy] [Action: Exit EarlyEconomy] [Score: 1.00]
[2026-12-08 18:53:56.390] [State: Expansion] [Action: Enter Expansion: Constructing Houses, Farms, and Barracks] [Score: 1.00]
```

### Result:
Thus the 3D Real-Time Strategy game **NeuroFront** was developed in Unity and adopted
three-layer AI technology (hierarchical FSM + utility scoring + adaptive counter-learning)
for the opponent.
