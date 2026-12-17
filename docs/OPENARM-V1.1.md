# MultiDojo² v1.1 — OpenArm real-scene reconstruction

## Included in this update / 本次更新

- A side-by-side recorded-real / reconstructed-simulation image, and the previously reviewed 75-second Data Scaling film (1080p).
- Published [OpenArm 1,000 demonstration collection](https://huggingface.co/datasets/WorldAgents-c/MultiDojo2/tree/main/openarm-training1000-v1): 500 independent native simulation executions plus 500 appearance derivatives; 900 training / 100 validation, with shared trajectories kept in the same split.
- 15 Hz RGB and paired 30 Hz actions; bilingual instructions audited against recorded object/container colors. Use the collection's own public loader rather than the older LMDB loader.
- 实拍／仿真对照图、75秒 Data Scaling 视频，以及已公开的1,000条 OpenArm 数据入口。模型展示与训练数据分别记录来源；本次不重新生成训练轨迹。

## What the evidence establishes / 已验证范围

The room presentation retains the original simulation operation geometry and physics settings. Its comparison checks cover 142 original physics prims and the effective physics-material bindings of 93 colliders; the native renderer also records its SDK-created physics scene. These are checks against the original simulation, not measured equality with the real room.

Training acceptance checks cover simulated grasp/contact, release, containment, support, return, prohibited contacts, media and data integrity. The previously audited maximum penetration was approximately 2.089 mm under the original 3 mm numerical threshold. Native state feedback and the original adjacent-link collision exclusions remain part of the simulation setup.

展示模型保留原仿真操作区的几何、物理属性与有效碰撞材质；这些全等检查的比较基准是原仿真。训练验收涵盖仿真抓取、接触、释放、包容、支撑、归位及数据完整性。

## Remaining differences / 仍存在的差异

Camera fitting is approximate. Perspective, lighting, reflections, clutter and robot poses still differ. Real mass, friction and actuator parameters have not all been empirically calibrated. Real/simulation motion in the film is aligned by editorial phase retiming, not by proof of identical controllers or timing. The original portrait footage is 720×1280; the 1080p film is a composed presentation with existing upscaling.

因此，本版本展示真实场景复现与物理约束下的仿真数据扩展，不声称实仿物理完全一致、零差距、相同控制器迁移或所有轨迹均可直接上机。场景对照图也不构成动力学等价证明。

The website distributes presentation media and data links, not a standalone simulator scene or the underlying third-party meshes/runtime. The training collection retains its own release terms. See [NOTICE.md](NOTICE.md).

## Provenance

The [machine-readable media record](assets/openarm-v1.1-provenance.json) binds the public media to the previously reviewed outputs and the immutable dataset publication revision. This website update does not modify any training payloads.
