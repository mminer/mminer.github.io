---
title: "2D Flocking in Unity: Burst Edition"
---

I mentioned in [2D Flocking in Unity](/2/03/17/2d-flocking-in-unity) that WebGL builds lack support for multithreading via Unity's jobs system. Good news: as of last year's 6.4 release that's no longer true. Here's that flocking script I wrote, Burstified[^1] and ready for the web.

```csharp
using Unity.Burst;
using Unity.Collections;
using UnityEngine;
using UnityEngine.Jobs;
using Random = UnityEngine.Random;

public class FlockFaster : MonoBehaviour
{
    [SerializeField, Min(0)] float spawnRadius = 5f;
    [SerializeField, Min(1)] int unitCount = 50;
    [SerializeField] Transform unitPrefab;

    [Header("Unit")]
    [SerializeField, Range(0, 360)] float fieldOfView = 270f;
    [SerializeField, Min(0)] float separationRadius = 1f;
    [SerializeField, Min(0)] float sightRadius = 3f;
    [SerializeField, Min(0)] float speed = 1f;
    [SerializeField, Min(0)] float steeringForce = 1f;

    Transform[] units;

    TransformAccessArray transformAccessArray;
    NativeArray<Vector2> unitPositions;
    NativeArray<Vector2> unitDirections;

    void Awake()
    {
        InstantiateUnits();

        transformAccessArray = new TransformAccessArray(units);
        unitPositions = new NativeArray<Vector2>(unitCount, Allocator.Persistent);
        unitDirections = new NativeArray<Vector2>(unitCount, Allocator.Persistent);
    }

    void Update()
    {
        for (var i = 0; i < units.Length; i++)
        {
            unitPositions[i] = units[i].position;
            unitDirections[i] = units[i].up;
        }

        var job = new FlockingJob
        {
            unitPositions = unitPositions,
            unitDirections = unitDirections,
            deltaTime = Time.deltaTime,
            fieldOfView = fieldOfView,
            separationRadius = separationRadius,
            sightRadius = sightRadius,
            speed = speed,
            steeringForce = steeringForce,
        };

        var jobHandle = job.Schedule(transformAccessArray);
        jobHandle.Complete();
    }

    void OnDestroy()
    {
        transformAccessArray.Dispose();
        unitPositions.Dispose();
        unitDirections.Dispose();
    }

    void InstantiateUnits()
    {
        units = new Transform[unitCount];

        for (var i = 0; i < unitCount; i++)
        {
            var position = Random.insideUnitCircle * spawnRadius;
            var rotation = Quaternion.Euler(0, 0, Random.Range(0, 360));
            units[i] = Instantiate(unitPrefab, position, rotation, transform);
        }
    }

    [BurstCompile]
    struct FlockingJob : IJobParallelForTransform
    {
        [ReadOnly] public NativeArray<Vector2> unitPositions;
        [ReadOnly] public NativeArray<Vector2> unitDirections;

        public float deltaTime;

        // Copied from inspector fields.
        public float fieldOfView;
        public float separationRadius;
        public float sightRadius;
        public float speed;
        public float steeringForce;

        public void Execute(int index, TransformAccess transform)
        {
            var unitPosition = unitPositions[index];
            var unitDirection = unitDirections[index];

            var neighborCount = 0;
            var averageNeighborPosition = Vector2.zero;
            var averageNeighborDirection = Vector2.zero;
            var separation = Vector2.zero;

            for (var i = 0; i < unitPositions.Length; i++)
            {
                if (i == index)
                {
                    continue;
                }

                var otherUnitPosition = unitPositions[i];
                var otherUnitDirection = unitDirections[i];

                var directionToOther = otherUnitPosition - unitPosition;
                var sqrDistanceToOther = directionToOther.sqrMagnitude;
                var isWithinSightRadius = sqrDistanceToOther <= sightRadius * sightRadius;

                if (!isWithinSightRadius)
                {
                    continue;
                }

                var angleToOther = Vector2.Angle(unitDirection, directionToOther);
                var isWithinFieldOfView = angleToOther <= fieldOfView / 2;

                if (!isWithinFieldOfView)
                {
                    continue;
                }

                neighborCount++;
                averageNeighborPosition += otherUnitPosition;
                averageNeighborDirection += otherUnitDirection;

                var isWithinSeparationRadius = sqrDistanceToOther <= separationRadius * separationRadius;

                if (isWithinSeparationRadius)
                {
                    separation -= directionToOther * separationRadius / sqrDistanceToOther;
                }
            }

            if (neighborCount > 0)
            {
                averageNeighborPosition /= neighborCount;
                averageNeighborDirection /= neighborCount;

                var cohesion = (averageNeighborPosition - unitPosition).normalized;
                var alignment = averageNeighborDirection.normalized;

                var up = Vector2.Lerp(unitDirection, cohesion + alignment + separation, steeringForce * deltaTime);
                transform.rotation = Quaternion.LookRotation(Vector3.forward, up);
            }

            transform.position += transform.rotation * Vector3.up * (speed * deltaTime);
        }
    }
}

```

If you compare [this script](https://gist.github.com/mminer/c3db0075166b39751219591621014470) to the [old one](https://gist.github.com/mminer/227ce5f4eaaf70d382e6823118ae031f) you'll see that little changed. `Update` now collects unit positions and directions into `NativeArray` and creates `FlockingJob` instances. `FlockingJob.Execute` runs the separation + cohesion + alignment logic that the old script ran sequentially for each unit. Burst takes care of the rest.

The speedup is dramatic. On my machine the old script simulates 1,000 units at an unusable ~8 fps. The new version simulates the same number at ~120 fps; plenty of CPU cycles left for all the other logic in your game. Best of all, it runs on web builds.

---

[^1]: By hand! AI could handle this conversion without breaking a sweat, but programming is fun. Don't let anybody tell you otherwise.
