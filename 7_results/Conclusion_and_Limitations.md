## Conclusion

This project examined the effect that uncertainty-aware improvements to Group Relative Policy Optimization (GRPO) had on performance, generalization ability, and computational efficiency.

The Qwen2.5-1.5B-Instruct model that was not fine-tuned attained success rates of only 9.3% and 6.0% in seen and unseen environments, respectively. On the other hand, after 150 training steps, the vanilla GRPO (V1) baseline attained success rates of 70.7% and 76.9%, respectively.

The improved version of Method A (V2), using entropy as the basis for uncertainty and skipping the uncertainty bonus in all-failure groups, scored 67.1% in seen environments and 67.9% in unseen environments. This is quite an achievement compared to the original version of V2, which achieved a success rate of only 1.4% in seen environments.

Still, the improved Method A could not surpass the simple GRPO baseline in the completed seed-0 experiment. Its success rates were 3.6 and 9.0 percentage points lower in the seen and unseen environments, respectively.

Performance at the task level demonstrated considerable variability among task types. Method A had the highest unseen success rate on heating tasks (95.0%) and the lowest on cleaning tasks (57.6%).

The computational expense for Method A was similar to that of the baseline method, requiring about 30 GPU-hours versus 32 GPU-hours for V1.

In conclusion, the preliminary results demonstrate the effectiveness of GRPO training. Nevertheless, the potential benefits of uncertainty-based improvements need to be experimentally validated.

## Limitations

The primary limitation of this experiment was limited GPU availability on the Sol HPC cluster. The inability to conduct further experiments resulted from long scheduling queues and limited resources.

Evaluation overhead and checkpoint restart costs may be additional factors influencing the computational cost comparison.

Moreover, the final experimental results for V3 and V4 were not available at the time of writing.

The available results for V1 and V2 are based on a single random seed, which limits the statistical reliability of the comparison. Additional experiments are needed to determine whether the observed performance differences are consistent across multiple seeds.

## Future Work

Future efforts could concentrate on running experiments with several random seeds and reporting mean success rates and standard deviations. Further study of uncertainty calibration using AUROC and analysis of task-specific failure cases could provide more insight into the suggested approaches.

A comparative analysis of all four configurations under comparable computational settings is essential for assessing the efficacy of uncertainty-aware GRPO.

## Experimental Results Visualization

### Model Performance Comparison
![Model Performance](model_performance.png)

### Training Computational Cost
![Training Cost](training_cost.png)

### Per-Task Performance
![Unseen Task Performance](unseen_task_performance.png)
