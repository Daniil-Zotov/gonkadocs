---
title: "#101 – Add GLM-5.3-Flash, remove Kimi-K2.6 and GLM-5.2-FP8 from PoC models"
description: "Add zai-org/GLM-5.3-Flash as a governance-approved model and PoC model. Remove moonshotai/Kimi-K2.6 and zai-org/GLM-5.2-FP8 from poc_params.models.

MiniMaxAI/MiniMax-M2.7 and deepseek-ai/DeepSeek-V4-"
template: proposals-proposals-main.html
---

# #101 – Add GLM-5.3-Flash, remove Kimi-K2.6 and GLM-5.2-FP8 from PoC models

<div class="prop-detail-header" markdown="1">

<span class="prop-badge prop-passed">Passed</span>

**Proposal ID:** `101`

**Type:** Register Model, Update Params

**Submit:** 2026-09-08 23:17 UTC

**Voting:** 2026-09-08 23:17 UTC → 2026-09-10 23:17 UTC

**Proposer:** [`gonka168rtjfkszuhcggg4dfyse4yh7xn9zwfglnkns2`](https://gonka.gg/address/gonka168rtjfkszuhcggg4dfyse4yh7xn9zwfglnkns2){:target="_blank"}



[View on gonka.gg](https://gonka.gg/network/proposals/101){:target="_blank"}

</div>

Add zai-org/GLM-5.3-Flash as a governance-approved model and PoC model. Remove moonshotai/Kimi-K2.6 and zai-org/GLM-5.2-FP8 from poc_params.models.

MiniMaxAI/MiniMax-M2.7 and deepseek-ai/DeepSeek-V4-Flash-0731 are not affected: their PoC parameters and weights remain unchanged. All other chain parameters remain unchanged.

The GLM-5.3-Flash model and its parameters were proposed by the kaitaku.ai team, independently validated by vbgd0, and are now proposed jointly. Release inputs, measurements and the reasoning behind the thresholds are in gonka-ai/gonka#1734.

GLM-5.3-Flash PoC parameters: seq_len 1024, dist_threshold 0.44, p_mismatch 0.10, p_value_threshold 0.05, weight_scale_factor 0.62; validation_threshold 0.951.

The weight_scale_factor was calibrated so that a B200 host switching its PoC model to GLM-5.3-Flash is expected to gain approximately 7% more weight relative to its current weight. For other GPUs the optimal model does not change.

The activation epoch (penalty_start_epoch) for GLM-5.3-Flash is 394.

---

## Final Tally


<div class="prop-tally">
  <div class="prop-tally-bar">
    <div class="prop-tally-yes" style="width:57.9%"></div>
    <div class="prop-tally-no" style="width:0.0%"></div>
    <div class="prop-tally-veto" style="width:0.0%"></div>
    <div class="prop-tally-abstain" style="width:0.6%"></div>
  </div>
  <div class="prop-tally-stats">
    <span class="prop-tally-yes-text">Yes <strong>99.0%</strong> (309,308)</span>
    <span class="prop-tally-no-text">No <strong>0.0%</strong> (0)</span>
    <span class="prop-tally-veto-text">Veto <strong>0.0%</strong> (0)</span>
    <span class="prop-tally-abstain-text">Abstain <strong>1.0%</strong> (3,168)</span>
    <span class="prop-tally-total-text">Total 312,476 votes</span>
    <span class="prop-tally-yes-text">✓ Turnout <strong>58.5%</strong> (312,476 / 534,063) · Quorum <strong>25%</strong> (133,515)</span>
  </div>
</div>



<h2 id="voters">Voters</h2>

<div class="prop-voters-wrap">
<table class="prop-voters">
<thead><tr><th>Voter</th><th>Vote</th></tr></thead>
<tbody>
<tr><td><a href="https://gonka.gg/address/gonka1qwfrtz9c7kcrfkrrlne2pkcye74mj6ce33xdkl" target="_blank" class="prop-voter-addr">gonka1qwfrtz…33xdkl</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka1p2lhgng7tcqju7emk989s5fpdr7k2c3ek6h26m" target="_blank" class="prop-voter-addr">gonka1p2lhgn…k6h26m</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka1rqm2u7lxzn7r68y0drcyhag6xnckpsnfmgd53t" target="_blank" class="prop-voter-addr">gonka1rqm2u7…mgd53t</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka1ym3np7guxart483yfdxnlztuazx22cjt0e4a2p" target="_blank" class="prop-voter-addr">gonka1ym3np7…0e4a2p</a></td><td><span class="prop-voter-option prop-vote-abstain">Abstain 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka1xwkesaxvdadh9wt9yyladu0r260s7whklcktds" target="_blank" class="prop-voter-addr">gonka1xwkesa…lcktds</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka18xeqnspxpg2vncufnjne485rkaagwvz7whyn0d" target="_blank" class="prop-voter-addr">gonka18xeqns…whyn0d</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka1830lqug50lse998x2lakk4pj5ypfumz5pasz0y" target="_blank" class="prop-voter-addr">gonka1830lqu…pasz0y</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka1gvpv7vhk5gyxhmf9u8sc8pw5j8fr6lzalyrmkx" target="_blank" class="prop-voter-addr">gonka1gvpv7v…lyrmkx</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka1gvrrhjmy4w4mayvs2s5l23edj8ertcmtd2v4zr" target="_blank" class="prop-voter-addr">gonka1gvrrhj…d2v4zr</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka1fundsnx5jdeye40xtcdh8v3zny9ytnz6ls252e" target="_blank" class="prop-voter-addr">gonka1fundsn…ls252e</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka1t0psqlz8fzhlqnaresvk5vxfmgv0te23mnwdad" target="_blank" class="prop-voter-addr">gonka1t0psql…mnwdad</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka10mmdjau4dnj8krs7sh7t7635ttnmq9u3vqgz09" target="_blank" class="prop-voter-addr">gonka10mmdja…vqgz09</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka1scskt6wpnjnumsah6kjphmdu87vjgvcxmn4rxv" target="_blank" class="prop-voter-addr">gonka1scskt6…mn4rxv</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka1346p2h8dn4kp98c5e93k5q64g0h7vxjxnd55fh" target="_blank" class="prop-voter-addr">gonka1346p2h…nd55fh</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka1kvmerzu64094dt9t62ea0cp75larh39ulzldum" target="_blank" class="prop-voter-addr">gonka1kvmerz…lzldum</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka1erprg28u792w5nfdvcwtgyhlmyx8tsjch06gkq" target="_blank" class="prop-voter-addr">gonka1erprg2…h06gkq</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka16dgkvx7mh609ntkzknckwaskgq9lcdp86j0skk" target="_blank" class="prop-voter-addr">gonka16dgkvx…6j0skk</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
<tr><td><a href="https://gonka.gg/address/gonka1u60wtn9dhadweeuq2gywcpx34fpfnuhmu7w0qq" target="_blank" class="prop-voter-addr">gonka1u60wtn…u7w0qq</a></td><td><span class="prop-voter-option prop-vote-yes">Yes 100.0%</span></td></tr>
</tbody>
</table>
</div>

---
## Messages

| # | Type |
| :- | :--- |
| 1 | `/inference.inference.MsgUpdateParams` |
| 2 | `/inference.inference.MsgRegisterModel` |

<details class="prop-contracts" markdown="1">
<summary markdown="1">Contract Details</summary>

```json
[
  {
    "@type": "/inference.inference.MsgUpdateParams",
    "authority": "gonka10d07y265gmmuvt4z0w9aw880jnsr700j2h5m33",
    "params": {
      "epoch_params": {
        "epoch_length": "15391",
        "epoch_multiplier": "1",
        "epoch_shift": "16980",
        "default_unit_of_compute_price": "100",
        "poc_stage_duration": "35",
        "poc_exchange_duration": "0",
        "poc_validation_delay": "5",
        "poc_validation_duration": "240",
        "set_new_validators_delay": "120",
        "inference_validation_cutoff": "2",
        "inference_pruning_epoch_threshold": "2",
        "inference_pruning_max": "5000",
        "poc_pruning_max": "1000",
        "poc_slot_allocation": {
          "value": "1",
          "exponent": -1
        },
        "confirmation_poc_safety_window": "500"
      },
      "validation_params": {
        "false_positive_rate": {
          "value": "5",
          "exponent": -2
        },
        "min_ramp_up_measurements": 10,
        "pass_value": {
          "value": "99",
          "exponent": -2
        },
        "min_validation_average": {
          "value": "1",
          "exponent": -2
        },
        "max_validation_average": {
          "value": "1",
          "exponent": 0
        },
        "expiration_blocks": "150",
        "epochs_to_max": "30",
        "full_validation_traffic_cutoff": "10000",
        "min_validation_halfway": {
          "value": "5",
          "exponent": -2
        },
        "min_validation_traffic_cutoff": "100",
        "miss_percentage_cutoff": {
          "value": "1",
          "exponent": -2
        },
        "miss_requests_penalty": {
          "value": "1",
          "exponent": 0
        },
        "timestamp_expiration": "300",
        "timestamp_advance": "30",
        "estimated_limits_per_block_kb": "0",
        "invalid_reputation_preserve": {
          "value": "0",
          "exponent": 0
        },
        "bad_participant_invalidation_rate": {
          "value": "18",
          "exponent": -2
        },
        "invalidation_h_threshold": {
          "value": "4",
          "exponent": 1
        },
        "downtime_good_percentage": {
          "value": "99",
          "exponent": -2
        },
        "downtime_bad_percentage": {
          "value": "99",
          "exponent": -2
        },
        "downtime_h_threshold": {
          "value": "1",
          "exponent": 9
        },
        "downtime_reputation_preserve": {
          "value": "0",
          "exponent": 0
        },
        "quick_failure_threshold": {
          "value": "1",
          "exponent": -6
        },
        "binom_test_p0": {
          "value": "1",
          "exponent": -1
        },
        "claim_validation_enabled": false,
        "logprobs_mode": "processed_logprobs"
      },
      "poc_params": {
        "default_difficulty": 5,
        "validation_sample_size": 200,
        "poc_data_pruning_epoch_threshold": "1",
        "weight_scale_factor": null,
        "model_params": null,
        "model_id": "",
        "seq_len": "0",
        "poc_v2_enabled": true,
        "confirmation_poc_v2_enabled": true,
        "stat_test": null,
        "validation_slots": 0,
        "poc_normalization_enabled": true,
        "poc_stronger_rng_enabled": false,
        "models": [
          {
            "model_id": "MiniMaxAI/MiniMax-M2.7",
            "seq_len": "1024",
            "stat_test": {
              "dist_threshold": {
                "value": "75",
                "exponent": -2
              },
              "p_mismatch": {
                "value": "1",
                "exponent": -1
              },
              "p_value_threshold": {
                "value": "5",
                "exponent": -2
              }
            },
            "weight_scale_factor": {
              "value": "3024",
              "exponent": -4
            },
            "penalty_start_epoch": "278",
            "dynamic_coefficient": null,
            "schemes": []
          },
          {
            "model_id": "deepseek-ai/DeepSeek-V4-Flash-0731",
            "seq_len": "1024",
            "stat_test": {
              "dist_threshold": {
                "value": "41",
                "exponent": -2
              },
              "p_mismatch": {
                "value": "1",
                "exponent": -1
              },
              "p_value_threshold": {
                "value": "5",
                "exponent": -2
              }
            },
            "weight_scale_factor": {
              "value": "246",
              "exponent": -3
            },
            "penalty_start_epoch": "360",
            "dynamic_coefficient": null,
            "schemes": []
          },
          {
            "model_id": "zai-org/GLM-5.3-Flash",
            "seq_len": "1024",
            "stat_test": {
              "dist_threshold": {
                "value": "44",
                "exponent": -2
              },
              "p_mismatch": {
                "value": "1",
                "exponent": -1
              },
              "p_value_threshold": {
                "value": "5",
                "exponent": -2
              }
            },
            "weight_scale_factor": {
              "value": "62",
              "exponent": -2
            },
            "penalty_start_epoch": "394",
            "dynamic_coefficient": null,
            "schemes": []
          }
        ],
        "validation_vote_threshold_bps": 5000,
        "dynamic_coefficient_params": null,
        "poc_scheme": "POC_SCHEME_PREFILL"
      },
      "tokenomics_params": {
        "subsidy_reduction_interval": {
          "value": "5",
          "exponent": -2
        },
        "subsidy_reduction_amount": {
          "value": "2",
          "exponent": -1
        },
        "current_subsidy_percentage": {
          "value": "9",
          "exponent": -1
        },
        "work_vesting_period": "180",
        "reward_vesting_period": "180"
      },
      "collateral_params": {
        "slash_fraction_invalid": {
          "value": "2",
          "exponent": -1
        },
        "slash_fraction_downtime": {
          "value": "1",
          "exponent": -1
        },
        "downtime_missed_percentage_threshold": {
          "value": "5",
          "exponent": -2
        },
        "grace_period_end_epoch": "180",
        "base_weight_ratio": {
          "value": "2",
          "exponent": -1
        },
        "collateral_per_weight_unit": {
          "value": "42",
          "exponent": -1
        }
      },
      "bitcoin_reward_params": {
        "use_bitcoin_rewards": true,
        "initial_epoch_reward": "323000000000000",
        "decay_rate": {
          "value": "-475",
          "exponent": -6
        },
        "genesis_epoch": "1",
        "utilization_bonus_factor": {
          "value": "5",
          "exponent": -1
        },
        "full_coverage_bonus_factor": {
          "value": "12",
          "exponent": -1
        },
        "partial_coverage_bonus_factor": {
          "value": "1",
          "exponent": -1
        }
      },
      "dynamic_pricing_params": {
        "stability_zone_lower_bound": {
          "value": "4",
          "exponent": -1
        },
        "stability_zone_upper_bound": {
          "value": "6",
          "exponent": -1
        },
        "price_elasticity": {
          "value": "5",
          "exponent": -2
        },
        "utilization_window_duration": "60",
        "min_per_token_price": "1",
        "base_per_token_price": "100",
        "grace_period_end_epoch": "90",
        "grace_period_per_token_price": "100"
      },
      "bandwidth_limits_params": {
        "estimated_limits_per_block_kb": "53760",
        "kb_per_input_token": {
          "value": "23",
          "exponent": -4
        },
        "kb_per_output_token": {
          "value": "64",
          "exponent": -2
        },
        "invalidations_limit": "500",
        "invalidations_sample_period": "120",
        "invalidations_limit_curve": "250",
        "minimum_concurrent_invalidations": 1,
        "max_inferences_per_block": "1000"
      },
      "confirmation_poc_params": {
        "expected_confirmations_per_epoch": "4",
        "alpha_threshold": {
          "value": "5",
          "exponent": -1
        },
        "slash_fraction": {
          "value": "0",
          "exponent": 0
        },
        "upgrade_protection_window": "500"
      },
      "genesis_guardian_params": {
        "network_maturity_threshold": "15000000",
        "network_maturity_min_height": "3000000",
        "guardian_addresses": [
          "gonkavaloper1y2a9p56kv044327uycmqdexl7zs82fs5lyang5",
          "gonkavaloper1dkl4mah5erqggvhqkpc8j3qs5tyuetgdc59d0v",
          "gonkavaloper1kx9mca3xm8u8ypzfuhmxey66u0ufxhs70mtf0e"
        ]
      },
      "developer_access_params": {
        "until_block_height": "2459367",
        "allowed_developer_addresses": [
          "gonka10fynmy2npvdvew0vj2288gz8ljfvmjs35lat8n",
          "gonka1v8gk5z7gcv72447yfcd2y8g78qk05yc4f3nk4w",
          "gonka1gndhek2h2y5849wf6tmw6gnw9qn4vysgljed0u",
          "gonka1z66ec2zedwpapp6jrj9raxgl93e5ec9z5my52h",
          "gonka1jw6xg0wun3g8m2fjm8lula82dw5p6jl8yp28mn",
          "gonka15sjedpgseutpnrjx2ge3mgau3s8ft5qzym9waa",
          "gonka1l4a2wtls9rgd2mnnj6mheml5xlq3kknngj4p7h",
          "gonka1f3yg5385n3f9pdw2g3dcjcnfqyej67hcu9vfet",
          "gonka15g5pu70k7l6hvdt8xl80h4mxe332762csupaeg",
          "gonka1uyqp5z3dveamfw4pmw7p7rfvwdvgzewnqrzhsu",
          "gonka18lluv53n4h9z34qu20vxcvypgdkhsg6nn2cl2d",
          "gonka1x7zh2277spp7jfqjhv0g5mnezg290xdr4kpfnk",
          "gonka1ddswmmmn38esxegjf6qw36mt4aqyw6etvysy5x",
          "gonka1kx9mca3xm8u8ypzfuhmxey66u0ufxhs7nm6wc5",
          "gonka1dkl4mah5erqggvhqkpc8j3qs5tyuetgdy552cp",
          "gonka1y2a9p56kv044327uycmqdexl7zs82fs5ryv5le",
          "gonka1p0uanq0aay6n3l4gtnshg63cy6vx3zgvkyc5lc",
          "gonka1khca2ht3m0nvpfghrxwgvnmj74t0sx6qzc2edd"
        ]
      },
      "participant_access_params": {
        "new_participant_registration_start_height": "2475000",
        "blocked_participant_addresses": [
          "gonka1blockedxxxxxxxxxxxxxxxxxxxxxx"
        ],
        "use_participant_allowlist": true,
        "participant_allowlist_until_block_height": "2475000"
      },
      "transfer_agent_access_params": {
        "allowed_transfer_addresses": [
          "gonka1y2a9p56kv044327uycmqdexl7zs82fs5ryv5le",
          "gonka1dkl4mah5erqggvhqkpc8j3qs5tyuetgdy552cp",
          "gonka1kx9mca3xm8u8ypzfuhmxey66u0ufxhs7nm6wc5",
          "gonka1ddswmmmn38esxegjf6qw36mt4aqyw6etvysy5x",
          "gonka10fynmy2npvdvew0vj2288gz8ljfvmjs35lat8n",
          "gonka1v8gk5z7gcv72447yfcd2y8g78qk05yc4f3nk4w",
          "gonka1gndhek2h2y5849wf6tmw6gnw9qn4vysgljed0u"
        ]
      },
      "devshard_escrow_params": {
        "min_amount": "50000000",
        "max_amount": "100000000000",
        "max_escrows_per_epoch": 500000,
        "group_size": 16,
        "allowed_creator_addresses": [
          "gonka10fynmy2npvdvew0vj2288gz8ljfvmjs35lat8n",
          "gonka1uyqp5z3dveamfw4pmw7p7rfvwdvgzewnqrzhsu",
          "gonka1sy7ug80wrnm6gk47creak0j5eagjpf7maqcqwk",
          "gonka1w66aw6jayepglwgz66qtunetr5nyw9ls7evq5g",
          "gonka1v8gk5z7gcv72447yfcd2y8g78qk05yc4f3nk4w",
          "gonka1gndhek2h2y5849wf6tmw6gnw9qn4vysgljed0u",
          "gonka1z66ec2zedwpapp6jrj9raxgl93e5ec9z5my52h",
          "gonka1jw6xg0wun3g8m2fjm8lula82dw5p6jl8yp28mn",
          "gonka15sjedpgseutpnrjx2ge3mgau3s8ft5qzym9waa",
          "gonka1l4a2wtls9rgd2mnnj6mheml5xlq3kknngj4p7h",
          "gonka1f3yg5385n3f9pdw2g3dcjcnfqyej67hcu9vfet",
          "gonka15g5pu70k7l6hvdt8xl80h4mxe332762csupaeg",
          "gonka1p0uanq0aay6n3l4gtnshg63cy6vx3zgvkyc5lc",
          "gonka1r2s0rwgskp6y4ed7qr7d25qdwjwlvpp6demv90",
          "gonka1ls8wqecwj369du8s2t9a223xu9sgvmzlw2ye9c",
          "gonka10wmset95nhgfjt4wklsyjqpx55m40zy3gha2pn",
          "gonka17ld2g62230w0erzexefzw03sw0adtuchr425rp",
          "gonka1t9akhsrqjkavh68c7cannlfdj58y25vsewfflt"
        ],
        "token_price": "10",
        "approved_versions": [
          {
            "name": "v3",
            "binary": "https://github.com/gonka-ai/gonka/releases/download/release%2Fv0.2.13-devshard-v3.0.0/devshardd.zip",
            "sha256": "ca1294fc8db3f0907a01f362eb4b13665f66d0fd12cfc6f01468b1e27f0bab63"
          },
          {
            "name": "v4",
            "binary": "https://github.com/gonka-ai/gonka/releases/download/release%2Fv0.2.15-devshard-v4.0.1/devshardd.zip",
            "sha256": "c80d098941fd18caf0159910c1b6c23140fce871f7ce903ceaad134cfe626b25"
          },
          {
            "name": "v4.1",
            "binary": "https://github.com/gonka-ai/gonka/releases/download/release%2Fdevshard%2Fv4.1.0/devshardd.zip",
            "sha256": "69e58e6b6c124fc218d3ed1e38d7853c0a8ce20df660d348fc28ccd249a1ccf1"
          }
        ],
        "max_nonce": 1000000,
        "devshard_requests_enabled": true,
        "default_inference_seal_grace_nonces": 160,
        "default_inference_seal_grace_seconds": 3600,
        "create_devshard_fee": "10000",
        "fee_per_nonce": "1000",
        "refusal_timeout": "60",
        "execution_timeout": "1920",
        "validation_rate": 1000,
        "vote_threshold_factor": 50,
        "default_auto_seal_every_n_nonces": 0
      },
      "fee_params": {
        "min_gas_price_ngonka": "0",
        "base_validation_gas": "500000",
        "gas_per_poc_count": "100",
        "enabled_fee_groups": [],
        "groups": []
      },
      "delegation_params": {
        "deploy_window": "500",
        "refusal_penalty": {
          "value": "1",
          "exponent": -1
        },
        "no_participation_penalty": {
          "value": "15",
          "exponent": -2
        },
        "delegation_share": {
          "value": "5",
          "exponent": -2
        },
        "w_threshold": {
          "value": "1",
          "exponent": -1
        },
        "v_min": "3",
        "cap_factor": {
          "value": "75",
          "exponent": -2
        },
        "initial_model_id": "MiniMaxAI/MiniMax-M2.7",
        "max_model_voting_power_percentage": {
          "value": "3",
          "exponent": -1
        }
      },
      "maintenance_params": {
        "maintenance_enabled": false,
        "maintenance_min_schedule_lead_blocks": "100",
        "maintenance_max_window_blocks": "200",
        "maintenance_max_concurrent_validators": 3,
        "maintenance_max_concurrent_power_bps": 1000,
        "maintenance_credit_cap_blocks": "400",
        "maintenance_credit_earn_per_successful_epoch_blocks": "20"
      },
      "poc_challenge_params": null,
      "epoch_validation_params": null,
      "tx_admission_params": null
    }
  },
  {
    "@type": "/inference.inference.MsgRegisterModel",
    "authority": "gonka10d07y265gmmuvt4z0w9aw880jnsr700j2h5m33",
    "proposed_by": "gonka10d07y265gmmuvt4z0w9aw880jnsr700j2h5m33",
    "id": "zai-org/GLM-5.3-Flash",
    "units_of_compute_per_token": "10000",
    "hf_repo": "zai-org/GLM-5.3-Flash",
    "hf_commit": "04c4e9e95c5da8862dced7e5056455116f83a7e0",
    "model_args": [
      "--max-model-len",
      "400000",
      "--kv-cache-dtype",
      "fp8",
      "--enable-auto-tool-choice",
      "--tool-call-parser",
      "glm47",
      "--reasoning-parser",
      "glm45",
      "--trust-remote-code"
    ],
    "v_ram": "560",
    "throughput_per_nonce": "1500",
    "validation_threshold": {
      "value": "951",
      "exponent": -3
    }
  }
]
```

</details>
