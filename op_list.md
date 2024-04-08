|  | op | file | 已标记 | 修改PR和状态|
| - | - | - | - | - |
| 1 | abs_p | paddle/fluid/operators/prim_ops/abs_p_op.cc | 删除 |   |
| 2 | adadelta | paddle/fluid/operators/optimizers/adadelta_op.cc |  |   |
| 3 | add_p | paddle/fluid/operators/prim_ops/add_p_op.cc | 删除 |   |
| 4 | add_position_encoding | paddle/fluid/operators/add_position_encoding_op.cc | 删除 | [63168](https://github.com/PaddlePaddle/Paddle/pull/63168)  |
| 5 | affine_channel | paddle/fluid/operators/affine_channel_op.cc<br />paddle/fluid/operators/affine_channel_op.cu<br />paddle/fluid/operators/affine_channel_op_xpu.cc |  |   |
| 6 | alltoall | paddle/fluid/operators/collective/alltoall_op.cc<br />paddle/fluid/operators/collective/alltoall_op.cu.cc |  |   |
| 7 | array_to_lod_tensor | paddle/fluid/operators/array_to_lod_tensor_op.cc | 删除 |   |
| 8 | assert | paddle/fluid/operators/assert_op.cc |  |   |
| 9 | assign_pos | paddle/fluid/operators/assign_pos_op.cc |  |   |
| 10 | attention_lstm | paddle/fluid/operators/attention_lstm_op.cc | 删除 |   |
| 11 | barrier | paddle/fluid/operators/collective/barrier_op.cc<br />paddle/fluid/operators/collective/barrier_op.cu.cc |  |   |
| 12 | batch_fc | paddle/fluid/operators/batch_fc_op.cc<br />paddle/fluid/operators/batch_fc_op.cu |  |   |
| 13 | batch_norm | paddle/fluid/operators/batch_norm_op.cc |  |   |
| 14 | beam_search | paddle/fluid/operators/beam_search_op.cc<br />paddle/fluid/operators/beam_search_op.cu.cc<br />paddle/fluid/operators/beam_search_op_xpu.cc |  |   |
| 15 | beam_search_decode | paddle/fluid/operators/beam_search_decode_op.cc<br />paddle/fluid/operators/beam_search_decode_op.cu.cc<br />paddle/fluid/operators/beam_search_decode_op_xpu.cc |  |   |
| 16 | bernoulli_p | paddle/fluid/operators/prim_ops/bernoulli_p_op.cc | 删除 | [63236](https://github.com/PaddlePaddle/Paddle/pull/63236) 待确认 |
| 17 | bicubic_interp | paddle/fluid/operators/interpolate_op.cc |  |   |
| 18 | bilateral_slice | paddle/fluid/operators/bilateral_slice_op.cc<br />paddle/fluid/operators/bilateral_slice_op.cu | 删除 |   |
| 19 | bilinear_interp | paddle/fluid/operators/interpolate_op.cc |  |   |
| 20 | bipartite_match | paddle/fluid/operators/detection/bipartite_match_op.cc | 删除 | [63168](https://github.com/PaddlePaddle/Paddle/pull/63168)  |
| 21 | box_clip | paddle/fluid/operators/detection/box_clip_op.cc<br />paddle/fluid/operators/detection/box_clip_op.cu | 删除 |   |
| 22 | box_decoder_and_assign | paddle/fluid/operators/detection/box_decoder_and_assign_op.cc<br />paddle/fluid/operators/detection/box_decoder_and_assign_op.cu | 删除 | [63168](https://github.com/PaddlePaddle/Paddle/pull/63168)  |
| 23 | bpr_loss | paddle/fluid/operators/bpr_loss_op.cc | 删除 | [63168](https://github.com/PaddlePaddle/Paddle/pull/63168)  |
| 24 | broadcast_p | paddle/fluid/operators/prim_ops/broadcast_p_op.cc | 删除 |   |
| 25 | c_allgather | paddle/fluid/operators/collective/c_allgather_op.cc<br />paddle/fluid/operators/collective/c_allgather_op.cu.cc<br />paddle/fluid/operators/collective/c_allgather_op_xpu.cc |  |   |
| 26 | c_allreduce_avg | paddle/fluid/operators/collective/c_allreduce_avg_op.cc<br />paddle/fluid/operators/collective/c_allreduce_avg_op.cu.cc |  |   |
| 27 | c_allreduce_max | paddle/fluid/operators/collective/c_allreduce_max_op.cc<br />paddle/fluid/operators/collective/c_allreduce_max_op.cu.cc<br />paddle/fluid/operators/collective/c_allreduce_max_op_xpu.cc |  |   |
| 28 | c_allreduce_min | paddle/fluid/operators/collective/c_allreduce_min_op.cc<br />paddle/fluid/operators/collective/c_allreduce_min_op.cu.cc<br />paddle/fluid/operators/collective/c_allreduce_min_op_xpu.cc |  |   |
| 29 | c_allreduce_prod | paddle/fluid/operators/collective/c_allreduce_prod_op.cc<br />paddle/fluid/operators/collective/c_allreduce_prod_op.cu.cc<br />paddle/fluid/operators/collective/c_allreduce_prod_op_xpu.cc |  |   |
| 30 | c_allreduce_sum | paddle/fluid/operators/collective/c_allreduce_sum_op.cc<br />paddle/fluid/operators/collective/c_allreduce_sum_op.cu.cc<br />paddle/fluid/operators/collective/c_allreduce_sum_op_xpu.cc |  |   |
| 31 | c_broadcast | paddle/fluid/operators/collective/c_broadcast_op.cc<br />paddle/fluid/operators/collective/c_broadcast_op.cu.cc<br />paddle/fluid/operators/collective/c_broadcast_op_xpu.cc |  |   |
| 32 | c_comm_init | paddle/fluid/operators/collective/c_comm_init_op.cc |  |   |
| 33 | c_comm_init_all | paddle/fluid/operators/collective/c_comm_init_all_op.cc<br />paddle/fluid/operators/collective/c_comm_init_all_op.cu.cc<br />paddle/fluid/operators/collective/c_comm_init_all_op_xpu.cc |  |   |
| 34 | c_comm_init_multitrainer | paddle/fluid/operators/collective/c_comm_init_multitrainer_op.cc |  |   |
| 35 | c_concat | paddle/fluid/operators/collective/c_concat_op.cc<br />paddle/fluid/operators/collective/c_concat_op.cu.cc<br />paddle/fluid/operators/collective/c_concat_op_xpu.cc |  |   |
| 36 | c_embedding | paddle/fluid/operators/collective/c_embedding_op.cc |  |   |
| 37 | c_gen_bkcl_id | paddle/fluid/operators/collective/c_gen_bkcl_id_op.cc |  |   |
| 38 | c_gen_nccl_id | paddle/fluid/operators/collective/c_gen_nccl_id_op.cc |  |   |
| 39 | c_gen_xccl_id | paddle/fluid/operators/collective/c_gen_xccl_id_op.cc |  |   |
| 40 | c_identity | paddle/fluid/operators/collective/c_identity_op.cc |  |   |
| 41 | c_reduce_avg | paddle/fluid/operators/collective/c_reduce_avg_op.cc<br />paddle/fluid/operators/collective/c_reduce_avg_op.cu.cc |  |   |
| 42 | c_reduce_max | paddle/fluid/operators/collective/c_reduce_max_op.cc<br />paddle/fluid/operators/collective/c_reduce_max_op.cu.cc<br />paddle/fluid/operators/collective/c_reduce_max_op_xpu.cc |  |   |
| 43 | c_reduce_min | paddle/fluid/operators/collective/c_reduce_min_op.cc<br />paddle/fluid/operators/collective/c_reduce_min_op.cu.cc<br />paddle/fluid/operators/collective/c_reduce_min_op_xpu.cc |  |   |
| 44 | c_reduce_prod | paddle/fluid/operators/collective/c_reduce_prod_op.cc<br />paddle/fluid/operators/collective/c_reduce_prod_op.cu.cc<br />paddle/fluid/operators/collective/c_reduce_prod_op_xpu.cc |  |   |
| 45 | c_reduce_sum | paddle/fluid/operators/collective/c_reduce_sum_op.cc<br />paddle/fluid/operators/collective/c_reduce_sum_op.cu.cc<br />paddle/fluid/operators/collective/c_reduce_sum_op_xpu.cc |  |   |
| 46 | c_reducescatter | paddle/fluid/operators/collective/c_reducescatter_op.cc<br />paddle/fluid/operators/collective/c_reducescatter_op.cu.cc |  |   |
| 47 | c_scatter | paddle/fluid/operators/collective/c_scatter_op.cc<br />paddle/fluid/operators/collective/c_scatter_op.cu.cc |  |   |
| 48 | c_softmax_with_cross_entropy | paddle/fluid/operators/collective/c_softmax_with_cross_entropy_op.cc<br />paddle/fluid/operators/collective/c_softmax_with_cross_entropy_op.cu<br />paddle/fluid/operators/collective/c_softmax_with_cross_entropy_op_xpu.cc |  |   |
| 49 | c_split | paddle/fluid/operators/collective/c_split_op.cc |  |   |
| 50 | c_sync_calc_stream | paddle/fluid/operators/collective/c_sync_calc_stream_op.cc<br />paddle/fluid/operators/collective/c_sync_calc_stream_op.cu.cc<br />paddle/fluid/operators/collective/c_sync_calc_stream_op_xpu.cc |  |   |
| 51 | c_sync_comm_stream | paddle/fluid/operators/collective/c_sync_comm_stream_op.cc<br />paddle/fluid/operators/collective/c_sync_comm_stream_op.cu.cc<br />paddle/fluid/operators/collective/c_sync_comm_stream_op_xpu.cc |  |   |
| 52 | c_wait_comm | paddle/fluid/operators/collective/c_wait_comm_op.cc |  |   |
| 53 | c_wait_compute | paddle/fluid/operators/collective/c_wait_compute_op.cc |  |   |
| 54 | cast | paddle/fluid/operators/cast_op.cc |  |   |
| 55 | cast_p | paddle/fluid/operators/prim_ops/cast_p_op.cc | 删除 |   |
| 56 | channel_shuffle | paddle/fluid/operators/channel_shuffle_op.cc |  |   |
| 57 | check_memory_continue | paddle/fluid/operators/check_memory_continue_op.cc | 删除 | [63168](https://github.com/PaddlePaddle/Paddle/pull/63168)  |
| 58 | chunk_eval | paddle/fluid/operators/chunk_eval_op.cc | 删除 |   |
| 59 | cinn_instruction_run | paddle/fluid/operators/cinn/cinn_instruction_run_op.cc<br />paddle/fluid/operators/cinn/cinn_instruction_run_op.cu.cc |  |   |
| 60 | cinn_launch | paddle/fluid/operators/cinn/cinn_launch_op.cc<br />paddle/fluid/operators/cinn/cinn_launch_op.cu.cc |  |   |
| 61 | class_center_sample | paddle/fluid/operators/class_center_sample_op.cu |  |   |
| 62 | collect_fpn_proposals | paddle/fluid/operators/detection/collect_fpn_proposals_op.cc<br />paddle/fluid/operators/detection/collect_fpn_proposals_op.cu |  |   |
| 63 | concat_p | paddle/fluid/operators/prim_ops/concat_p_op.cc | 删除 |   |
| 64 | conditional_block | paddle/fluid/operators/controlflow/conditional_block_op.cc |  |   |
| 65 | conditional_block_infer | paddle/fluid/operators/controlflow/conditional_block_infer_op.cc | 删除 |   |
| 66 | conv2d_inception_fusion | paddle/fluid/operators/fused/fusion_conv_inception_op.cc<br />paddle/fluid/operators/fused/fusion_conv_inception_op.cu | 删除 |   |
| 67 | copy_cross_scope | paddle/fluid/operators/copy_cross_scope_op.cc | 删除 | [63168](https://github.com/PaddlePaddle/Paddle/pull/63168)  |
| 68 | correlation | paddle/fluid/operators/correlation_op.cc<br />paddle/fluid/operators/correlation_op.cu |  |   |
| 69 | cos_p | paddle/fluid/operators/prim_ops/cos_p_op.cc | 删除 |   |
| 70 | create_ctr_reader | paddle/fluid/operators/reader/create_ctr_reader_op.cc |  |   |
| 71 | create_custom_reader | paddle/fluid/operators/reader/create_custom_reader_op.cc | 删除 | [63168](https://github.com/PaddlePaddle/Paddle/pull/63168)  |
| 72 | create_py_reader | paddle/fluid/operators/reader/create_py_reader_op.cc | 删除 |   |
| 73 | crf_decoding | paddle/fluid/operators/crf_decoding_op.cc | 删除 | [63168](https://github.com/PaddlePaddle/Paddle/pull/63168)  |
| 74 | crop | paddle/fluid/operators/crop_op.cc |  |   |
| 75 | cross_entropy | paddle/fluid/operators/cross_entropy_op.cc<br />paddle/fluid/operators/cross_entropy_op.cu | 删除 |   |
| 76 | cross_entropy2 | paddle/fluid/operators/cross_entropy_op.cc<br />paddle/fluid/operators/cross_entropy_op.cu | 删除 |   |
| 77 | ctc_align | paddle/fluid/operators/ctc_align_op.cc<br />paddle/fluid/operators/ctc_align_op.cu | 删除 |   |
| 78 | cudnn_lstm | paddle/fluid/operators/cudnn_lstm_op.cc | 删除 | [63168](https://github.com/PaddlePaddle/Paddle/pull/63168)  |
| 79 | cvm | paddle/fluid/operators/cvm_op.cc<br />paddle/fluid/operators/cvm_op.cu |  |   |
| 80 | data_norm | paddle/fluid/operators/data_norm_op.cc<br />paddle/fluid/operators/data_norm_op.cu |  |   |
| 81 | decayed_adagrad | paddle/fluid/operators/optimizers/decayed_adagrad_op.cc |  |   |
| 82 | deformable_conv_v1 | paddle/fluid/operators/deformable_conv_v1_op.cc |  |   |
| 83 | deformable_psroi_pooling | paddle/fluid/operators/deformable_psroi_pooling_op.cc<br />paddle/fluid/operators/deformable_psroi_pooling_op.cu | 删除 | [63168](https://github.com/PaddlePaddle/Paddle/pull/63168)  |
| 84 | delete_var | paddle/fluid/operators/delete_var_op.cc | 删除 |   |
| 85 | density_prior_box | paddle/fluid/operators/detection/density_prior_box_op.cc<br />paddle/fluid/operators/detection/density_prior_box_op.cu | 删除 | [63168](https://github.com/PaddlePaddle/Paddle/pull/63168)  |
| 86 | depend | paddle/fluid/operators/controlflow/depend_op.cc | 删除 |   |
| 87 | dequantize | paddle/fluid/operators/dequantize_op.cc |  |   |
| 88 | dequantize_abs_max | paddle/fluid/operators/dequantize_abs_max_op.cc<br />paddle/fluid/operators/dequantize_abs_max_op.cu |  |   |
| 89 | dequantize_linear | paddle/fluid/operators/quantize_linear_op.cc |  |   |
| 90 | dequantize_log | paddle/fluid/operators/dequantize_log_op.cc<br />paddle/fluid/operators/dequantize_log_op.cu |  |   |
| 91 | dequeue | paddle/fluid/operators/dequeue_op.cc | 删除 |   |
| 92 | detection_map | paddle/fluid/operators/detection_map_op.cc | 删除 |   |
| 93 | dgc | paddle/fluid/operators/dgc_op.cc |  |   |
| 94 | dgc_clip_by_norm | paddle/fluid/operators/dgc_clip_by_norm_op.cc<br />paddle/fluid/operators/dgc_clip_by_norm_op.cu |  |   |
| 95 | dgc_momentum | paddle/fluid/operators/optimizers/dgc_momentum_op.cc |  |   |
| 96 | distribute_fpn_proposals | paddle/fluid/operators/detection/distribute_fpn_proposals_op.cc |  |   |
| 97 | distributed_fused_lamb | paddle/fluid/operators/optimizers/distributed_fused_lamb_op.cc<br />paddle/fluid/operators/optimizers/distributed_fused_lamb_op.cu |  |   |
| 98 | distributed_fused_lamb_init | paddle/fluid/operators/optimizers/distributed_fused_lamb_init_op.cc |  |   |
| 99 | distributed_lookup_table | paddle/fluid/operators/pscore/distributed_lookup_table_op.cc<br />paddle/fluid/operators/pscore/distributed_lookup_table_op.cu.cc |  |   |
| 100 | distributed_push_sparse | paddle/fluid/operators/pscore/distributed_push_sparse_op.cc<br />paddle/fluid/operators/pscore/distributed_push_sparse_op.cu.cc |  |   |
| 101 | div_p | paddle/fluid/operators/prim_ops/div_p_op.cc | 删除 |   |
| 102 | dlnne_engine | paddle/fluid/operators/dlnne/dlnne_engine_op.cc | 删除 |   |
| 103 | dpsgd | paddle/fluid/operators/optimizers/dpsgd_op.cc |  |   |
| 104 | dropout | paddle/fluid/operators/dropout_op.cc |  |   |
| 105 | dropout_nd | paddle/fluid/operators/dropout_op.cc | 删除 |   |
| 106 | elementwise_add | paddle/fluid/operators/elementwise/elementwise_add_op.cc |  |   |
| 107 | elementwise_div | paddle/fluid/operators/elementwise/elementwise_div_op.cc |  |   |
| 108 | elementwise_mul | paddle/fluid/operators/elementwise/elementwise_mul_op.cc |  |   |
| 109 | elementwise_sub | paddle/fluid/operators/elementwise/elementwise_sub_op.cc |  |   |
| 110 | enqueue | paddle/fluid/operators/enqueue_op.cc | 删除 |   |
| 111 | eq_p | paddle/fluid/operators/prim_ops/eq_p_op.cc | 删除 |   |
| 112 | erf_p | paddle/fluid/operators/prim_ops/erf_p_op.cc | 删除 |   |
| 113 | exp_p | paddle/fluid/operators/prim_ops/exp_p_op.cc | 删除 |   |
| 114 | expand | paddle/fluid/operators/expand_op.cc |  |   |
| 115 | fake_channel_wise_dequantize_max_abs | paddle/fluid/operators/fake_dequantize_op.cc<br />paddle/fluid/operators/fake_dequantize_op.cu |  |   |
| 116 | fake_channel_wise_quantize_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |  |   |
| 117 | fake_channel_wise_quantize_dequantize_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |  |   |
| 118 | fake_dequantize_max_abs | paddle/fluid/operators/fake_dequantize_op.cc<br />paddle/fluid/operators/fake_dequantize_op.cu |  |   |
| 119 | fake_init | paddle/fluid/operators/pscore/fake_init_op.cc |  |   |
| 120 | fake_quantize_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |  |   |
| 121 | fake_quantize_dequantize_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |  |   |
| 122 | fake_quantize_dequantize_moving_average_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |  |   |
| 123 | fake_quantize_moving_average_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |  |   |
| 124 | fake_quantize_range_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |  |   |
| 125 | faster_tokenizer | paddle/fluid/operators/string/faster_tokenizer_op.cc | 删除 |   |
| 126 | feed | paddle/fluid/operators/controlflow/feed_op.cc |  |   |
| 127 | fetch | paddle/fluid/operators/controlflow/fetch_op.cc |  |   |
| 128 | fetch_barrier | paddle/fluid/operators/pscore/fetch_barrier_op.cc |  |   |
| 129 | fetch_v2 | paddle/fluid/operators/controlflow/fetch_v2_op.cc |  |   |
| 130 | fill | paddle/fluid/operators/fill_op.cc |  |   |
| 131 | fill_constant | paddle/fluid/operators/fill_constant_op.cc |  |   |
| 132 | fill_constant_batch_size_like | paddle/fluid/operators/fill_constant_batch_size_like_op.cc |  |   |
| 133 | fill_constant_p | paddle/fluid/operators/prim_ops/fill_constant_p_op.cc | 删除 |   |
| 134 | fill_zeros_like | paddle/fluid/operators/fill_zeros_like_op.cc<br />paddle/fluid/operators/fill_zeros_like_op.cu.cc | 删除 | [63238](https://github.com/PaddlePaddle/Paddle/pull/63238)  |
| 135 | fill_zeros_like2 | paddle/fluid/operators/fill_zeros_like_op.cc<br />paddle/fluid/operators/fill_zeros_like_op.cu.cc | 删除 |   |
| 136 | flatten2 | paddle/fluid/operators/flatten_op.cc | 删除 |   |
| 137 | fsp | paddle/fluid/operators/fsp_op.cc<br />paddle/fluid/operators/fsp_op.cu | 删除 |   |
| 138 | ftrl | paddle/fluid/operators/optimizers/ftrl_op.cc<br />paddle/fluid/operators/optimizers/ftrl_op.cu |  |   |
| 139 | fused_adam | paddle/fluid/operators/fused/fused_adam_op.cc |  |   |
| 140 | fused_attention | paddle/fluid/operators/fused/fused_attention_op.cc<br />paddle/fluid/operators/fused/fused_attention_op.cu |  |   |
| 141 | fused_batch_norm_act | paddle/fluid/operators/fused/fused_bn_activation_op.cc |  |   |
| 142 | fused_bn_add_activation | paddle/fluid/operators/fused/fused_bn_add_activation_op.cc |  |   |
| 143 | fused_conv2d | paddle/fluid/operators/fused/fused_conv2d_op.cc |  |   |
| 144 | fused_conv3d | paddle/fluid/operators/fused/fused_conv2d_op.cc |  |   |
| 145 | fused_elementwise_add | paddle/fluid/operators/fused/fused_elementwise_op.cc |  |   |
| 146 | fused_elementwise_div | paddle/fluid/operators/fused/fused_elementwise_op.cc |  |   |
| 147 | fused_elementwise_mul | paddle/fluid/operators/fused/fused_elementwise_op.cc |  |   |
| 148 | fused_elementwise_sub | paddle/fluid/operators/fused/fused_elementwise_op.cc |  |   |
| 149 | fused_elemwise_activation | paddle/fluid/operators/fused/fused_elemwise_activation_op.cc<br />paddle/fluid/operators/fused/fused_elemwise_activation_op.cu | 删除 |   |
| 150 | fused_elemwise_add_activation | paddle/fluid/operators/fused/fused_elemwise_activation_op.cc<br />paddle/fluid/operators/fused/fused_elemwise_activation_op.cu |  |   |
| 151 | fused_embedding_fc_lstm | paddle/fluid/operators/fused/fused_embedding_fc_lstm_op.cc |  |   |
| 152 | fused_embedding_seq_pool | paddle/fluid/operators/fused/fused_embedding_seq_pool_op.cc | 删除 | [63239](https://github.com/PaddlePaddle/Paddle/pull/63239)  |
| 153 | fused_feedforward | paddle/fluid/operators/fused/fused_feedforward_op.cc<br />paddle/fluid/operators/fused/fused_feedforward_op.cu |  |   |
| 154 | fused_gate_attention | paddle/fluid/operators/fused/fused_gate_attention_op.cc<br />paddle/fluid/operators/fused/fused_gate_attention_op.cu | 删除 |   |
| 155 | fused_gemm_epilogue | paddle/fluid/operators/fused/fused_gemm_epilogue_op.cc |  |   |
| 156 | fused_matmul | paddle/fluid/operators/fused/fused_matmul_op.cc |  |   |
| 157 | fused_multi_transformer | paddle/fluid/operators/fused/fused_multi_transformer_op.cc<br />paddle/fluid/operators/fused/fused_multi_transformer_op.cu |  |   |
| 158 | fused_multi_transformer_int8 | paddle/fluid/operators/fused/fused_multi_transformer_int8_op.cc<br />paddle/fluid/operators/fused/fused_multi_transformer_int8_op.cu |  |   |
| 159 | fused_seqpool_cvm | paddle/fluid/operators/fused/fused_seqpool_cvm_op.cc<br />paddle/fluid/operators/fused/fused_seqpool_cvm_op.cu | 删除 |   |
| 160 | fused_softmax_mask | paddle/fluid/operators/fused_softmax_mask_op.cc |  |   |
| 161 | fused_softmax_mask_upper_triangle | paddle/fluid/operators/fused_softmax_mask_upper_triangle_op.cc |  |   |
| 162 | fused_softplus | paddle/fluid/operators/fused/fused_softplus_op.cc | 删除 |   |
| 163 | fused_token_prune | paddle/fluid/operators/fused_token_prune_op.cc<br />paddle/fluid/operators/fused_token_prune_op.cu |  |   |
| 164 | fused_transpose | paddle/fluid/operators/fused/fused_transpose_op.cc |  |   |
| 165 | fusion_group | paddle/fluid/operators/fused/fusion_group_op.cc |  |   |
| 166 | fusion_lstm | paddle/fluid/operators/fused/fusion_lstm_op.cc |  |   |
| 167 | fusion_seqpool_concat | paddle/fluid/operators/fused/fusion_seqpool_concat_op.cc |  |   |
| 168 | fusion_seqpool_cvm_concat | paddle/fluid/operators/fused/fusion_seqpool_cvm_concat_op.cc |  |   |
| 169 | gather_p | paddle/fluid/operators/prim_ops/gather_p_op.cc | 删除 |   |
| 170 | ge_p | paddle/fluid/operators/prim_ops/ge_p_op.cc | 删除 |   |
| 171 | gen_bkcl_id | paddle/fluid/operators/collective/gen_bkcl_id_op.cc |  |   |
| 172 | gen_nccl_id | paddle/fluid/operators/collective/gen_nccl_id_op.cc |  |   |
| 173 | generate_mask_labels | paddle/fluid/operators/detection/generate_mask_labels_op.cc | 删除 |   |
| 174 | generate_proposal_labels | paddle/fluid/operators/detection/generate_proposal_labels_op.cc | 删除 |   |
| 175 | generate_proposals | paddle/fluid/operators/detection/generate_proposals_op.cc |  |   |
| 176 | get_places | paddle/fluid/operators/controlflow/get_places_op.cc | 删除 |   |
| 177 | get_tensor_from_selected_rows | paddle/fluid/operators/get_tensor_from_selected_rows_op.cc |  |   |
| 178 | global_gather | paddle/fluid/operators/collective/global_gather_op.cc<br />paddle/fluid/operators/collective/global_gather_op.cu.cc |  |   |
| 179 | global_scatter | paddle/fluid/operators/collective/global_scatter_op.cc<br />paddle/fluid/operators/collective/global_scatter_op.cu.cc |  |   |
| 180 | grad_add | paddle/fluid/operators/elementwise/elementwise_add_op.cc |  |   |
| 181 | gru | paddle/fluid/operators/gru_op.cc<br />paddle/fluid/operators/gru_op.cu.cc |  |   |
| 182 | gru_unit | paddle/fluid/operators/gru_unit_op.cc<br />paddle/fluid/operators/gru_unit_op.cu | 删除 |   |
| 183 | gt_p | paddle/fluid/operators/prim_ops/gt_p_op.cc | 删除 |   |
| 184 | hash | paddle/fluid/operators/hash_op.cc |  |   |
| 185 | heter_listen_and_serv | paddle/fluid/operators/pscore/heter_listen_and_serv_op.cc | 删除 | [63259](https://github.com/PaddlePaddle/Paddle/pull/63259)  |
| 186 | hierarchical_sigmoid | paddle/fluid/operators/hierarchical_sigmoid_op.cc |  |   |
| 187 | hinge_loss | paddle/fluid/operators/hinge_loss_op.cc | 删除 | [63240](https://github.com/PaddlePaddle/Paddle/pull/63240)  |
| 188 | im2sequence | paddle/fluid/operators/im2sequence_op.cc | 删除 | [63247](https://github.com/PaddlePaddle/Paddle/pull/63247)  |
| 189 | increment | paddle/fluid/operators/increment_op.cc |  |   |
| 190 | iou_similarity | paddle/fluid/operators/detection/iou_similarity_op.cc<br />paddle/fluid/operators/detection/iou_similarity_op.cu<br />paddle/fluid/operators/detection/iou_similarity_op_xpu.cc | 删除 | [63248](https://github.com/PaddlePaddle/Paddle/pull/63248) 删除，待业务方确认 |
| 191 | ipu_runtime | paddle/fluid/operators/ipu/ipu_runtime_op.cc |  |   |
| 192 | isinf | paddle/fluid/operators/isfinite_op.cc |  |   |
| 193 | isnan | paddle/fluid/operators/isfinite_op.cc |  |   |
| 194 | l1_norm | paddle/fluid/operators/l1_norm_op.cc |  |   |
| 195 | lars_momentum | paddle/fluid/operators/optimizers/lars_momentum_op.cc |  |   |
| 196 | limit_by_capacity | paddle/fluid/operators/limit_by_capacity_op.cc |  |   |
| 197 | linear_chain_crf | paddle/fluid/operators/linear_chain_crf_op.cc | 删除 |   |
| 198 | linear_interp | paddle/fluid/operators/interpolate_op.cc |  |   |
| 199 | listen_and_serv | paddle/fluid/operators/pscore/listen_and_serv_op.cc |  |   |
| 200 | lite_engine | paddle/fluid/operators/lite/lite_engine_op.cc | 删除 |   |
| 201 | load | paddle/fluid/operators/load_op.cc | 删除 |   |
| 202 | load_combine | paddle/fluid/operators/load_combine_op.cc<br />paddle/fluid/operators/load_combine_op.cu<br />paddle/fluid/operators/load_combine_op_xpu.cc |  |   |
| 203 | load_sr | paddle/fluid/operators/load_op.cc |  |   |
| 204 | locality_aware_nms | paddle/fluid/operators/detection/locality_aware_nms_op.cc | 删除 | [63252](https://github.com/PaddlePaddle/Paddle/pull/63252)  |
| 205 | lod_array_length | paddle/fluid/operators/lod_array_length_op.cc |  |   |
| 206 | lod_rank_table | paddle/fluid/operators/lod_rank_table_op.cc | 删除 |   |
| 207 | lod_reset | paddle/fluid/operators/lod_reset_op.cc<br />paddle/fluid/operators/lod_reset_op.cu | 删除 |   |
| 208 | lod_tensor_to_array | paddle/fluid/operators/lod_tensor_to_array_op.cc | 删除 |   |
| 209 | log_loss | paddle/fluid/operators/log_loss_op_xpu.cc |  |   |
| 210 | log_p | paddle/fluid/operators/prim_ops/log_p_op.cc | 删除 |   |
| 211 | logical_and | paddle/fluid/operators/controlflow/logicaland_op_xpu.cc |  |   |
| 212 | logical_or | paddle/fluid/operators/controlflow/logicalor_op_xpu.cc |  |   |
| 213 | logicalnot | paddle/fluid/operators/controlflow/logicalnot_op_xpu.cc |  |   |
| 214 | logspace | paddle/fluid/operators/logspace_op.cc |  |   |
| 215 | logsumexp | paddle/fluid/operators/reduce_ops/logsumexp_op.cc |  |   |
| 216 | lookup_table | paddle/fluid/operators/lookup_table_op.cc | 删除 |   |
| 217 | lookup_table_dequant | paddle/fluid/operators/lookup_table_dequant_op.cc | 删除 |   |
| 218 | lrn | paddle/fluid/operators/lrn_op.cc<br />paddle/fluid/operators/lrn_op.cu |  |   |
| 219 | lstm | paddle/fluid/operators/lstm_op.cc<br />paddle/fluid/operators/lstm_op.cu.cc |  |   |
| 220 | margin_cross_entropy | paddle/fluid/operators/margin_cross_entropy_op.cu |  |   |
| 221 | match_matrix_tensor | paddle/fluid/operators/match_matrix_tensor_op.cc |  |   |
| 222 | matmul | paddle/fluid/operators/matmul_op.cc |  |   |
| 223 | matmul_p | paddle/fluid/operators/prim_ops/matmul_p_op.cc | 删除 |   |
| 224 | max_p | paddle/fluid/operators/prim_ops/max_p_op.cc | 删除 |   |
| 225 | max_sequence_len | paddle/fluid/operators/max_sequence_len_op.cc | 删除 |   |
| 226 | memcpy | paddle/fluid/operators/memcpy_op.cc |  |   |
| 227 | memcpy_d2h | paddle/fluid/operators/memcpy_d2h_op.cc |  |   |
| 228 | memcpy_h2d | paddle/fluid/operators/memcpy_h2d_op.cc |  |   |
| 229 | merge_lod_tensor | paddle/fluid/operators/merge_lod_tensor_op.cc | 删除 | [63241](https://github.com/PaddlePaddle/Paddle/pull/63241)  |
| 230 | merge_lod_tensor_infer | paddle/fluid/operators/merge_lod_tensor_op.cc | 删除 |   |
| 231 | mine_hard_examples | paddle/fluid/operators/detection/mine_hard_examples_op.cc | 删除 | [63262](https://github.com/PaddlePaddle/Paddle/pull/63262) 删除，待业务方确认 |
| 232 | minus | paddle/fluid/operators/minus_op.cc | 删除 |   |
| 233 | mish | paddle/fluid/operators/activation_op.cc |  |   |
| 234 | modified_huber_loss | paddle/fluid/operators/modified_huber_loss_op.cc<br />paddle/fluid/operators/modified_huber_loss_op.cu | 删除 |   |
| 235 | moe | paddle/fluid/operators/moe_op.cc |  |   |
| 236 | moving_average_abs_max_scale | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |  |   |
| 237 | mp_allreduce_sum | paddle/fluid/operators/collective/mp_allreduce_sum_op.cc<br />paddle/fluid/operators/collective/mp_allreduce_sum_op.cu.cc<br />paddle/fluid/operators/collective/mp_allreduce_sum_op_xpu.cc |  |   |
| 238 | mul | paddle/fluid/operators/mul_op.cc |  |   |
| 239 | mul_p | paddle/fluid/operators/prim_ops/mul_p_op.cc | 删除 |   |
| 240 | multi_gru | paddle/fluid/operators/fused/multi_gru_op.cc |  |   |
| 241 | multiclass_nms | paddle/fluid/operators/detection/multiclass_nms_op.cc | 删除 | [63261](https://github.com/PaddlePaddle/Paddle/pull/63261)  |
| 242 | multiclass_nms2 | paddle/fluid/operators/detection/multiclass_nms_op.cc | 删除 | [63261](https://github.com/PaddlePaddle/Paddle/pull/63261)  |
| 243 | ncclAllReduce | paddle/fluid/operators/nccl/nccl_op.cc<br />paddle/fluid/operators/nccl/nccl_op.cu.cc | 删除 |   |
| 244 | ncclBcast | paddle/fluid/operators/nccl/nccl_op.cc<br />paddle/fluid/operators/nccl/nccl_op.cu.cc | 删除 |   |
| 245 | ncclInit | paddle/fluid/operators/nccl/nccl_op.cc | 删除 |   |
| 246 | ncclReduce | paddle/fluid/operators/nccl/nccl_op.cc<br />paddle/fluid/operators/nccl/nccl_op.cu.cc | 删除 |   |
| 247 | nce | paddle/fluid/operators/nce_op.cc |  |   |
| 248 | ne_p | paddle/fluid/operators/prim_ops/ne_p_op.cc | 删除 |   |
| 249 | nearest_interp | paddle/fluid/operators/interpolate_op.cc |  |   |
| 250 | nop | paddle/fluid/operators/nop_op.cc |  |   |
| 251 | number_count | paddle/fluid/operators/number_count_op.cc |  |   |
| 252 | op_name | paddle/fluid/operators/reader/reader_op_registry.h |  |   |
| 253 | p_send | paddle/fluid/operators/p_send_op.cc | 删除 |   |
| 254 | p_send_array | paddle/fluid/operators/p_send_op.cc | 删除 |   |
| 255 | pad | paddle/fluid/operators/pad_op.cc |  |   |
| 256 | pad2d | paddle/fluid/operators/pad2d_op.cc | 删除 |   |
| 257 | partial_allgather | paddle/fluid/operators/collective/partial_allgather_op.cc<br />paddle/fluid/operators/collective/partial_allgather_op.cu.cc |  |   |
| 258 | partial_concat | paddle/fluid/operators/partial_concat_op.cc<br />paddle/fluid/operators/partial_concat_op.cu |  |   |
| 259 | partial_recv | paddle/fluid/operators/collective/partial_recv_op.cc<br />paddle/fluid/operators/collective/partial_recv_op.cu.cc |  |   |
| 260 | partial_send | paddle/fluid/operators/collective/partial_send_op.cc<br />paddle/fluid/operators/collective/partial_send_op.cu.cc |  |   |
| 261 | partial_sum | paddle/fluid/operators/partial_sum_op.cc |  |   |
| 262 | polygon_box_transform | paddle/fluid/operators/detection/polygon_box_transform_op.cc<br />paddle/fluid/operators/detection/polygon_box_transform_op.cu | 删除 | [63265](https://github.com/PaddlePaddle/Paddle/pull/63265)  |
| 263 | positive_negative_pair | paddle/fluid/operators/positive_negative_pair_op.cc | 删除 | [63265](https://github.com/PaddlePaddle/Paddle/pull/63265)  |
| 264 | pow2_decay_with_linear_warmup | paddle/fluid/operators/optimizers/pow2_decay_with_linear_warmup_op.cc | 删除 |   |
| 265 | pow_p | paddle/fluid/operators/prim_ops/pow_p_op.cc | 删除 |   |
| 266 | precision_recall | paddle/fluid/operators/metrics/precision_recall_op.cc | 删除 |   |
| 267 | print | paddle/fluid/operators/print_op.cc |  |   |
| 268 | proximal_gd | paddle/fluid/operators/optimizers/proximal_gd_op.cc<br />paddle/fluid/operators/optimizers/proximal_gd_op.cu | 删除 | [63265](https://github.com/PaddlePaddle/Paddle/pull/63265)  |
| 269 | prune_gate_by_capacity | paddle/fluid/operators/prune_gate_by_capacity_op.cc |  |   |
| 270 | pull_box_extended_sparse | paddle/fluid/operators/pull_box_extended_sparse_op.cc<br />paddle/fluid/operators/pull_box_extended_sparse_op.cu | 删除 |   |
| 271 | pull_box_sparse | paddle/fluid/operators/pull_box_sparse_op.cc<br />paddle/fluid/operators/pull_box_sparse_op.kps |  |   |
| 272 | pull_gpups_sparse | paddle/fluid/operators/pull_gpups_sparse_op.cc<br />paddle/fluid/operators/pull_gpups_sparse_op.cu |  |   |
| 273 | pull_sparse | paddle/fluid/operators/pull_sparse_op.cc |  |   |
| 274 | pull_sparse_v2 | paddle/fluid/operators/pull_sparse_v2_op.cc |  |   |
| 275 | push_box_extended_sparse | paddle/fluid/operators/pull_box_extended_sparse_op.cc<br />paddle/fluid/operators/pull_box_extended_sparse_op.cu | 删除 |   |
| 276 | push_box_sparse | paddle/fluid/operators/pull_box_sparse_op.cc<br />paddle/fluid/operators/pull_box_sparse_op.kps | 删除 |   |
| 277 | push_dense | paddle/fluid/operators/push_dense_op.cc |  |   |
| 278 | push_gpups_sparse | paddle/fluid/operators/pull_gpups_sparse_op.cc<br />paddle/fluid/operators/pull_gpups_sparse_op.cu |  |   |
| 279 | push_sparse | paddle/fluid/operators/pull_sparse_op.cc |  |   |
| 280 | push_sparse_v2 | paddle/fluid/operators/pull_sparse_v2_op.cc |  |   |
| 281 | py_func | paddle/fluid/operators/py_func_op.cc | 删除 |   |
| 282 | pylayer | paddle/fluid/operators/controlflow/pylayer_op.cc |  |   |
| 283 | pyramid_hash | paddle/fluid/operators/pyramid_hash_op.cc | 删除 | [63265](https://github.com/PaddlePaddle/Paddle/pull/63265)  |
| 284 | quantize | paddle/fluid/operators/quantize_op.cc |  |   |
| 285 | quantize_linear | paddle/fluid/operators/quantize_linear_op.cc<br />paddle/fluid/operators/quantize_linear_op.cu |  |   |
| 286 | random_routing | paddle/fluid/operators/random_routing_op.cc |  |   |
| 287 | rank_attention | paddle/fluid/operators/rank_attention_op.cc<br />paddle/fluid/operators/rank_attention_op.cu | 删除 |   |
| 288 | rank_loss | paddle/fluid/operators/rank_loss_op.cc | 删除 | [63258](https://github.com/PaddlePaddle/Paddle/pull/63258) 删除，待业务方确认 |
| 289 | read | paddle/fluid/operators/reader/read_op.cc | 删除 |   |
| 290 | read_file | paddle/fluid/operators/read_file_op.cc |  |   |
| 291 | read_from_array | paddle/fluid/operators/controlflow/tensor_array_read_write_op.cc |  |   |
| 292 | recurrent | paddle/fluid/operators/recurrent_op.cc | 删除 |   |
| 293 | recv_v2 | paddle/fluid/operators/collective/recv_v2_op.cc<br />paddle/fluid/operators/collective/recv_v2_op.cu.cc |  |   |
| 294 | reduce_mean | paddle/fluid/operators/reduce_ops/reduce_mean_op.cc |  |   |
| 295 | reduce_sum_p | paddle/fluid/operators/prim_ops/reduce_sum_p_op.cc | 删除 |   |
| 296 | reorder_lod_tensor_by_rank | paddle/fluid/operators/reorder_lod_tensor_by_rank_op.cc | 删除 |   |
| 297 | repeat_interleave | paddle/fluid/operators/repeat_interleave_op.cc |  |   |
| 298 | requantize | paddle/fluid/operators/requantize_op.cc |  |   |
| 299 | reshape | paddle/fluid/operators/reshape_op.cc |  |   |
| 300 | reshape2 | paddle/fluid/operators/reshape_op.cc |  |   |
| 301 | reshape_p | paddle/fluid/operators/prim_ops/reshape_p_op.cc | 删除 |   |
| 302 | resnet_basic_block | paddle/fluid/operators/fused/resnet_basic_block_op.cc<br />paddle/fluid/operators/fused/resnet_basic_block_op_xpu.cc | 删除 |   |
| 303 | resnet_unit | paddle/fluid/operators/fused/resnet_unit_op.cc<br />paddle/fluid/operators/fused/resnet_unit_op.cu<br />paddle/fluid/operators/fused/resnet_unit_op_xpu.cc | 删除 |   |
| 304 | retinanet_detection_output | paddle/fluid/operators/detection/retinanet_detection_output_op.cc | 删除 |   |
| 305 | retinanet_target_assign | paddle/fluid/operators/detection/rpn_target_assign_op.cc | 删除 |   |
| 306 | row_conv | paddle/fluid/operators/row_conv_op.cc<br />paddle/fluid/operators/row_conv_op.cu |  |   |
| 307 | rpn_target_assign | paddle/fluid/operators/detection/rpn_target_assign_op.cc | 删除 |   |
| 308 | rrelu | paddle/fluid/operators/rrelu_op.cc |  |   |
| 309 | rsqrt_p | paddle/fluid/operators/prim_ops/rsqrt_p_op.cc | 删除 |   |
| 310 | run_program | paddle/fluid/operators/run_program_op.cc<br />paddle/fluid/operators/run_program_op.cu |  |   |
| 311 | sampling_id | paddle/fluid/operators/sampling_id_op.cc<br />paddle/fluid/operators/sampling_id_op.cu<br />paddle/fluid/operators/sampling_id_op_xpu.cc | 删除 |   |
| 312 | save | paddle/fluid/operators/save_op.cc | 删除 |   |
| 313 | save_combine | paddle/fluid/operators/save_combine_op.cc |  |   |
| 314 | save_combine_tensor | paddle/fluid/operators/save_combine_op.cc<br />paddle/fluid/operators/save_combine_op.cu |  |   |
| 315 | save_combine_vocab | paddle/fluid/operators/save_combine_op.cc<br />paddle/fluid/operators/save_combine_op.cu |  |   |
| 316 | save_sr | paddle/fluid/operators/save_op.cc |  |   |
| 317 | scatter_add_p | paddle/fluid/operators/prim_ops/scatter_add_p_op.cc | 删除 |   |
| 318 | seed | paddle/fluid/operators/seed_op.cc<br />paddle/fluid/operators/seed_op.cu |  |   |
| 319 | select_input | paddle/fluid/operators/select_input_op.cc |  |   |
| 320 | select_output | paddle/fluid/operators/select_output_op.cc |  |   |
| 321 | select_p | paddle/fluid/operators/prim_ops/select_p_op.cc | 删除 |   |
| 322 | send | paddle/fluid/operators/pscore/send_op.cc |  |   |
| 323 | send_and_recv | paddle/fluid/operators/pscore/send_and_recv_op.cc |  |   |
| 324 | send_barrier | paddle/fluid/operators/pscore/send_barrier_op.cc |  |   |
| 325 | send_v2 | paddle/fluid/operators/collective/send_v2_op.cc<br />paddle/fluid/operators/collective/send_v2_op.cu.cc |  |   |
| 326 | sequence_concat | paddle/fluid/operators/sequence_ops/sequence_concat_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_concat_op.cu.cc | 删除 | [63235](https://github.com/PaddlePaddle/Paddle/pull/63235) 待确认 |
| 327 | sequence_conv | paddle/fluid/operators/sequence_ops/sequence_conv_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_conv_op.cu.cc<br />paddle/fluid/operators/sequence_ops/sequence_conv_op_xpu.cc | 删除 | [63288](https://github.com/PaddlePaddle/Paddle/pull/63288)  |
| 328 | sequence_enumerate | paddle/fluid/operators/sequence_ops/sequence_enumerate_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_enumerate_op.cu | 删除 |   |
| 329 | sequence_erase | paddle/fluid/operators/sequence_ops/sequence_erase_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_erase_op.cu | 删除 |   |
| 330 | sequence_expand | paddle/fluid/operators/sequence_ops/sequence_expand_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_expand_op.cu | 删除 |   |
| 331 | sequence_expand_as | paddle/fluid/operators/sequence_ops/sequence_expand_as_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_expand_as_op.cu | 删除 |   |
| 332 | sequence_mask | paddle/fluid/operators/sequence_ops/sequence_mask_op.cc |  |   |
| 333 | sequence_pad | paddle/fluid/operators/sequence_ops/sequence_pad_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_pad_op.cu | 删除 |   |
| 334 | sequence_pool | paddle/fluid/operators/sequence_ops/sequence_pool_op.cc | 删除 |   |
| 335 | sequence_reshape | paddle/fluid/operators/sequence_ops/sequence_reshape_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_reshape_op.cu | 删除 |   |
| 336 | sequence_reverse | paddle/fluid/operators/sequence_ops/sequence_reverse_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_reverse_op.cu | 删除 |   |
| 337 | sequence_scatter | paddle/fluid/operators/sequence_ops/sequence_scatter_op.cc | 删除 |   |
| 338 | sequence_slice | paddle/fluid/operators/sequence_ops/sequence_slice_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_slice_op.cu | 删除 |   |
| 339 | sequence_softmax | paddle/fluid/operators/sequence_ops/sequence_softmax_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_softmax_op.cu |  |   |
| 340 | sequence_unpad | paddle/fluid/operators/sequence_ops/sequence_unpad_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_unpad_op.cu<br />paddle/fluid/operators/sequence_ops/sequence_unpad_op_xpu.cc | 删除 |   |
| 341 | set_value | paddle/fluid/operators/set_value_op.cc |  |   |
| 342 | share_data | paddle/fluid/operators/share_data_op.cc<br />paddle/fluid/operators/share_data_op.cu |  |   |
| 343 | shrink_rnn_memory | paddle/fluid/operators/shrink_rnn_memory_op.cc | 删除 |   |
| 344 | shuffle_batch | paddle/fluid/operators/shuffle_batch_op.cc |  |   |
| 345 | shuffle_channel | paddle/fluid/operators/shuffle_channel_op.cc<br />paddle/fluid/operators/shuffle_channel_op.cu |  |   |
| 346 | similarity_focus | paddle/fluid/operators/similarity_focus_op.cc | 删除 |   |
| 347 | sin_p | paddle/fluid/operators/prim_ops/sin_p_op.cc | 删除 |   |
| 348 | slice | paddle/fluid/operators/slice_op.cc |  |   |
| 349 | slice_assign_p | paddle/fluid/operators/prim_ops/slice_assign_p_op.cc | 删除 |   |
| 350 | slice_select_p | paddle/fluid/operators/prim_ops/slice_select_p_op.cc | 删除 |   |
| 351 | soft_relu | paddle/fluid/operators/activation_op.cc<br />paddle/fluid/operators/soft_relu_op.cu |  |   |
| 352 | sparse_attention | paddle/fluid/operators/sparse_attention_op.cc<br />paddle/fluid/operators/sparse_attention_op.cu |  |   |
| 353 | sparse_indices | paddle/fluid/operators/sparse_manual_op.cc |  |   |
| 354 | sparse_momentum | paddle/fluid/operators/optimizers/sparse_momentum_op.cc<br />paddle/fluid/operators/optimizers/sparse_momentum_op.cu |  |   |
| 355 | split | paddle/fluid/operators/split_op.cc |  |   |
| 356 | split_lod_tensor | paddle/fluid/operators/split_lod_tensor_op.cc | 删除 |   |
| 357 | split_p | paddle/fluid/operators/prim_ops/split_p_op.cc | 删除 |   |
| 358 | spp | paddle/fluid/operators/spp_op.cc<br />paddle/fluid/operators/spp_op.cu.cc | 删除 |   |
| 359 | sqrt_p | paddle/fluid/operators/prim_ops/sqrt_p_op.cc | 删除 |   |
| 360 | stft | paddle/fluid/operators/stft_op.cc |  |   |
| 361 | sub_p | paddle/fluid/operators/prim_ops/sub_p_op.cc | 删除 |   |
| 362 | sum | paddle/fluid/operators/sum_op.cc |  |   |
| 363 | sync_batch_norm | paddle/fluid/operators/sync_batch_norm_op.cc<br />paddle/fluid/operators/sync_batch_norm_op.cu |  |   |
| 364 | sync_batch_norm_coo | paddle/fluid/operators/sync_batch_norm_op.cu |  |   |
| 365 | tanh_p | paddle/fluid/operators/prim_ops/tanh_p_op.cc | 删除 |   |
| 366 | tdm_child | paddle/fluid/operators/tdm_child_op.cc | 删除 |   |
| 367 | tdm_sampler | paddle/fluid/operators/tdm_sampler_op.cc |  |   |
| 368 | teacher_student_sigmoid_loss | paddle/fluid/operators/teacher_student_sigmoid_loss_op.cc | 删除 |   |
| 369 | temporal_shift | paddle/fluid/operators/temporal_shift_op.cu |  |   |
| 370 | tensor_array_to_tensor | paddle/fluid/operators/tensor_array_to_tensor_op.cc |  |   |
| 371 | tensorrt_engine | paddle/fluid/operators/tensorrt/tensorrt_engine_op.cc |  |   |
| 372 | tile | paddle/fluid/operators/tile_op.cc |  |   |
| 373 | top_k | paddle/fluid/operators/top_k_op.cc | 删除 |   |
| 374 | transfer_dtype | paddle/fluid/operators/cast_op.cc | 删除 |   |
| 375 | transfer_layout | paddle/fluid/operators/transfer_layout_op.cc |  |   |
| 376 | transpose | paddle/fluid/operators/transpose_op.cc |  |   |
| 377 | transpose2 | paddle/fluid/operators/transpose_op.cc |  |   |
| 378 | transpose_p | paddle/fluid/operators/prim_ops/transpose_p_op.cc | 删除 |   |
| 379 | trilinear_interp | paddle/fluid/operators/interpolate_op.cc |  |   |
| 380 | uniform_random_batch_size_like | paddle/fluid/operators/uniform_random_batch_size_like_op.cc<br />paddle/fluid/operators/uniform_random_batch_size_like_op.cu |  |   |
| 381 | uniform_random_inplace | paddle/fluid/operators/uniform_random_inplace_op_xpu.cc |  |   |
| 382 | uniform_random_p | paddle/fluid/operators/prim_ops/uniform_random_p_op.cc | 删除 |   |
| 383 | unique_with_counts | paddle/fluid/operators/unique_with_counts_op.cc | 删除 |   |
| 384 | unzip | paddle/fluid/operators/unzip_op.cc<br />paddle/fluid/operators/unzip_op.cu | 删除 |   |
| 385 | var_conv_2d | paddle/fluid/operators/var_conv_2d_op.cc | 删除 | [63243](https://github.com/PaddlePaddle/Paddle/pull/63243) 删除，待业务方确认 |
| 386 | while | paddle/fluid/operators/controlflow/while_op.cc |  |   |
| 387 | write_to_array | paddle/fluid/operators/controlflow/tensor_array_read_write_op.cc |  |   |
| 388 | yolo_box_head | paddle/fluid/operators/fused/yolo_box_head_op.cc<br />paddle/fluid/operators/fused/yolo_box_head_op.cu |  |   |
| 389 | yolo_box_post | paddle/fluid/operators/fused/yolo_box_post_op.cc<br />paddle/fluid/operators/fused/yolo_box_post_op.cu |  |   |
