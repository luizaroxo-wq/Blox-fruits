# 🐉 Dragon East Spawner

Sistema de spawn de dragões para jogos com temática oriental.

## ✨ Features
- Spawn contínuo ou por waves
- Sistema de peso para diferentes dragões
- Níveis variáveis
- Pontos de spawn configuráveis
- Suporte Unity (C#) e Roblox (Luau)

## 🚀 Uso Rápido

### Unity
```csharp
DragonEastSpawner spawner = gameObject.AddComponent<DragonEastSpawner>();
spawner.spawnInterval = 5f;
spawner.maxDragons = 15;
