# Transfer of a PushT first-search gate to navigation and arm control

## Scope and prior evidence

Prospective protocol V5. This record concerns only the future formal seed ranges below. Prior work on PushT informed the score and candidate rules. A separate local feasibility pilot has been conducted with 128 unlabeled, 256 calibration and 512 evaluation tasks per domain. Pilot evidence informed this protocol, including the direct-failure safeguard, and is excluded from all confirmatory estimates. No formal labels are to be generated before public posting. Report the permanent registration URL and UTC date, protocol hash, both calibration decisions, all endpoints and any deviations, even for null or negative results. An OSF registration is a registry record. A public Git commit alone would be a timestamped protocol disclosure with weaker provenance and must be labeled accordingly.

The selected channel is a public GitHub commit, not a registry submission. Only the protocol and hashes are disclosed. The separate feasibility pilot was reviewed before this commit. No pilot records enter the estimates. The two calibration locks will be saved locally before any formal test. Public disclosure of findings or underlying data is outside this record.

## Hypotheses and interventions

Can the frozen PushT V4 search gate save first-stage CEM evaluations in both new domains while protecting tasks that benefit from search? The two prespecified strategies are A, transfer the gate with its original cutoff 0.03618935049442532, and B, transfer its scoring function and recalibrate only the cutoff within each target domain. Neither strategy retrains features, regression weights or the agent. Success for a strategy across domains requires passing in BOTH domains. A failure of A with success of B would support threshold adaptation under this protocol, not universal zero-shot generalization. No optimality or speedup claim is an endpoint.

Use official INTACT-JEPA single-environment goal E1 seed 3072 weights from the same release for each target agent. Transfer the decision rule only. The PushT feature order, clipping at four training standard deviations and logistic coefficients are fixed. The score is sqrt(q × (g + s)), where q predicts direct failure and g and s are the mean and standard deviation of 24 bootstrap predictors of a first-search rescue. Extract all 18 features before any CEM scoring. A task skips when score ≤ cutoff. No true states or labels enter the decision.

## Population, exclusions and action scaling

Use stable-worldmodel 0.1.0 environments and generated states. This is a transfer study, not a reproduction of archived official benchmark success rates. Use 224 × 224 RGB pairs, zero initial action history, 25 physical actions per planning segment and at most two segments. Use normalized action means zero, isotropic standard deviations 1/sqrt(2) for navigation and 1/sqrt(3) for the arm, chosen as directional and uniform action proxies. Clamp executed actions to [−1,1] per component. Replan directly on any unfinished second segment using the last five executed actions. Stop on first success.

- TwoRoom. Sample same versus opposite room and starting side by independent fair coins. Sample both positions uniformly in their respective rooms, x in [22,98] or [126,202], y in [22,202]. Resample positions while preserving side choices until straight-line separation exceeds 35 and route length is 45 to 205 pixels, measured via the door center (112,49) when crossing. Default dynamics with speed 5 and a vertical wall. Success requires distance strictly below 16. Report same-room and cross-room strata.
- Reacher. Use DM Control 1.0.31, MuJoCo 3.3.3, qpos_match and action repeat two. From the seeded reset, generate a reachable target with 25 iid uniform two-component controls in [−1,1]. Exclude only tasks whose maximum absolute joint displacement is ≤0.10 rad before any policy evaluation. Restore identical physical state and randomization for each branch. Success requires both absolute joint errors below 0.05 rad. Report initial joint displacement ≤0.5 versus >0.5 rad.

## Sampling and locking sequence

Accepted tasks per environment are 512 unlabeled reference, 1536 calibration, 2048 final test. No interim testing or optional stopping. TwoRoom seeds start at 103000000, 104000000 and 105000000 respectively. Reacher adds 100000000. Advance by one per attempted draw within each million-seed interval until the accepted count is reached. Pilot ranges used offsets 0, 1 and 2 million instead of 3, 4 and 5 million. Use NumPy default_rng for generated controls and room points. Search draws per task use CUDA seeds 8 × task seed + j for j in {1,2,3}. Process in batches of 32. Validate feature finiteness, identity of rendered observations on reset, per-domain disjoint image-pair hashes and disjoint seeds. Infrastructure interruptions resume from completed batches. A failed integrity check stops analysis for investigation and explicit disclosure. No post-outcome removal or replacement of hard tasks.

1. Publicly register this plan with the SHA-256 of the complete file in the registration description, or disclose the identical file in a public commit if that channel is chosen. Verify the public receipt and record the URL, digest and UTC time before producing any formal data.
2. For each environment, take the linear empirical percentiles {5,10,15,20,25,30,35,40,45,50,60,70,80,90,100} of unlabeled reference scores as B candidates. No outcome collection in this split.
3. Use only the independent calibration split to choose the largest candidate having ≥10% skipped, ≤0.4% of all calibration tasks lost, ≤2% of skips lost and ≤5% of skips failing Direct. No qualifying cutoff means no skips and failure of the coverage criterion. These are empirical screens only. Save both calibration locks and hashes before generating either formal test split. No changes after opening the final samples.
4. Evaluate A and B on identical final tasks, reporting frozen thresholds, numerator and denominator of every risk and coverage, exact bounds, success counts and seed-wise differences. Archive input hashes and audit log. Technical deviations require a dated amendment and separate exploratory labeling where applicable.

## Outcomes, error control and decision rule

For each task, evaluate D (direct in both stages) once and F_j (one first-stage CEM round with 128 candidate slots, 16 elites and one mean rescore, then direct continuation) with three noise streams. Selected outcome is D on a skip, F_j otherwise. A loss is a skipped task with D failure and at least one F_j success. A gain is a skipped task with D success and at least one F_j failure. Do not count three streams as three independent tasks. Joint failures count against the direct-failure safeguard. Coverage is the fraction of tasks skipped. One saved first search equals 128 candidate slots and a mean rescore.

There are four strategy-by-environment claims. Control familywise error at 0.05 via a Bonferroni level of 0.0125 per claim. Within a claim all four criteria must hold, using an intersection-union rule with one-sided 98.75% exact Clopper–Pearson bounds for each criterion. No simultaneous coverage of all individual bounds is asserted. Assume approximately independent task draws within each environment conditional on a fixed rule. Conditional denominators are skipped tasks. Zero skips imply failure, with conditional upper bounds set to 1 by convention.

- Lower bound on coverage >10%.
- Upper bound on all-task loss <1%.
- Upper bound on loss conditional on skipping <5%.
- Upper bound on Direct failure conditional on skipping <10%.

All-task loss conservatively bounds the expected success-rate decline relative to the three-stream first-search reference. A 25% observed saving is a secondary ambition only, changed from the earlier PushT target and declared before this formal experiment. Fixed skip counts of 8/32 by low score versus random priority are exploratory comparisons. Report gains, absolute success, component risks, raw savings and score clipping by environment, including strata. Report absolute baseline performance even when low. Low loss does not indicate good control when both policies fail. No subgroup or secondary results can reverse a primary failure. No extrapolation to arbitrary noise distributions, real robots, new checkpoints or other simulators.

## Source references

- https://github.com/zju3dv/INTACT-JEPA
- https://huggingface.co/INTACT-JEPA/INTACT/tree/51a7ad90193c69b8e247a1cf434d90d4a416ae1f
- https://pypi.org/project/stable-worldmodel/0.1.0/

TwoRoom weights SHA-256 0cbafe0d2390dfd32a21a70d233d337d386c0a8e0cf3a205ade40f09a8e82cf6. Reacher weights SHA-256 f04ce2a803a5ea86823447d9989b4b829d5335dab5f7d01c53aa1b56570fb72a.

## Frozen implementation hashes (SHA-256)

~~~json
{
  "risk_v2/features.py": "cc37520a94a05fb3cfb0876d0c0592ba9662d928d0371676e537a52e05675b65",
  "risk_v3/timing.py": "099c751c37c4426bc6e5ea4f537d3220894e2a741778ab16332f4640372dcc69",
  "risk_v4/locked.json": "3967a060d52dd483e977dabe098d3dc31e1d4b910f3cfba060d3b1c7be3068d2",
  "risk_v4/model.json": "510b57cd0327f724ad938f14a4457ea6cfd27b83b1d8c91ae1a11af119b80133",
  "risk_v4/protocol.json": "c48f482edb9385e1e0db14277a8aaa4bff36d0d8b9c214ddba06f4ed78135c2e",
  "risk_v4/skip_first.py": "e4b43a4a0a7e97f80f20eb67c8954034b9e23cb525599fa85e174474b1147b08",
  "risk_v5/analysis_v5.py": "7c1b68992bdbf18b0245b2ea0180d0417377dfad5757d344240f6b582ceb9788",
  "risk_v5/collect.py": "9aa9dac4a866461bab4d6c19179dab4d8b45718c1a753ef41ede57b7239e5bac",
  "risk_v5/prereg.py": "1e59e0ab41b1f42d0c3a7e49001509cf66e96fe55738a37bb3f6d89fe6cbeb5d",
  "risk_v5/run_registered.py": "9fb23571f7a2e68b63b2b06280ca1e79ba1b1f889d9f9024d260df3e82cfe924",
  "risk_v5/spec.md": "ef6670f90b03ecf6b2e882c4771f37bc2e2b488af75122a37e7590262d7cae2a",
  "risk_v5/worlds.py": "541063f14e69d09d6e01cfefe8c2eef8256a7cdb7ee4e33587a2dcb933b3d90c",
  "runtime.py": "b82cd5b9f248499e9540f7668fadaf6ccf29e99b25363184a2a2be0157fbca91",
  "validation/selector.py": "6a22c5a30604dfee08af0045975a2f995795640912748e5526f208df59898f87",
  "vendor/intact/abcd_solvers.py": "bb3aecc6129ff729c9f25f3ccc93b2b2e71672ebb3f38a00ccd2f6391a25f951",
  "vendor/intact/jepa.py": "8c2c04f5b388757fc8427c759acc4ae6ed42ec4e1403205d5199f9cc22b7268f",
  "vendor/intact/module.py": "d9ffcb0d178ae3b375c9b0f33ac48a118ae606aec3a26d734f3e9881d6870f5f",
  "vendor/stable_worldmodel/envs/dmcontrol/custom_tasks/reacher.py": "e5e2e82c0621efca7b4c3c194f422c946db59edb12db7735fbe8bdcf12e37e7c",
  "vendor/stable_worldmodel/envs/dmcontrol/dmcontrol.py": "13d55bf73f9b7f8a9b5a2b380e12750e253a391716e64e65f795b1c9fff8bc08",
  "vendor/stable_worldmodel/envs/dmcontrol/reacher.py": "7d58845f0a3412a1f8d52c0e2305fd8ca2889745ea38429ff08ccf2a8b561f65",
  "vendor/stable_worldmodel/envs/two_room/env.py": "5e1d392de5b02472062dbe872aded67fd465fcc8f7eaa1c02a753b2fc31c61f0",
  "vendor/stable_worldmodel/solver/cem.py": "a6662e7f1f2c6ecaf0a8527255d531aa05ed583339aabdf2798d0206382ef51b",
  "vendor/stable_worldmodel/spaces.py": "73079b2a66dace087abc7c417691e3cc339887866915553e21d0936a362229eb"
}
~~~
