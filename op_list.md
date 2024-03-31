分类<br />
1. 算子已经有V2版本，V1不需要了<br />
	2. 算子没有在Paddle框架内任何地方调用（除了单测）<br />
	3. 算子在xxx地方仍有使用，需要迁移到PHI<br />

为空是没有找到依赖

|  | op | file | 分类 | python/test目录存在文件 |
| - | - | - | - | - |
| 1 | abs_p | paddle/fluid/operators/prim_ops/abs_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 2 | adadelta | paddle/fluid/operators/optimizers/adadelta_op.cc | 1 | paddle/phi/kernels/cpu/adadelta_kernel.cc<br />paddle/phi/kernels/gpu/adadelta_kernel.cu<br />paddle/phi/kernels/xpu/adadelta_kernel.cc |
| 3 | add_p | paddle/fluid/operators/prim_ops/add_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 4 | add_position_encoding | paddle/fluid/operators/add_position_encoding_op.cc | 2 | test/legacy_test/test_add_position_encoding_op.py |
| 5 | affine_channel | paddle/fluid/operators/affine_channel_op.cc<br />paddle/fluid/operators/affine_channel_op.cu<br />paddle/fluid/operators/affine_channel_op_xpu.cc | 2 | test/xpu/test_affine_channel_op_xpu.py<br />test/legacy_test/test_affine_channel_op.py<br />test/ir/inference/test_trt_convert_affine_channel.py |
| 6 | alloc_float_status | paddle/fluid/operators/amp/alloc_float_status_op.cc | 3 | python/paddle/incubate/optimizer/pipeline.py |
| 7 | alltoall | paddle/fluid/operators/collective/alltoall_op.cc<br />paddle/fluid/operators/collective/alltoall_op.cu.cc | 3 | python/paddle/distributed/communication/stream/all_to_all.py |
| 8 | array_to_lod_tensor | paddle/fluid/operators/array_to_lod_tensor_op.cc |  |  |
| 9 | assert | paddle/fluid/operators/assert_op.cc | 1 | paddle/phi/kernels/assert_kernel.cc |
| 10 | assign_pos | paddle/fluid/operators/assign_pos_op.cc | 1 | paddle/phi/kernels/cpu/assign_pos_kernel.cc<br />paddle/phi/kernels/gpu/assign_pos_kernel.cu |
| 11 | attention_lstm | paddle/fluid/operators/attention_lstm_op.cc | 2 | test/legacy_test/test_attention_lstm_op.py |
| 12 | barrier | paddle/fluid/operators/collective/barrier_op.cc<br />paddle/fluid/operators/collective/barrier_op.cu.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 13 | batch_fc | paddle/fluid/operators/batch_fc_op.cc<br />paddle/fluid/operators/batch_fc_op.cu | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 14 | batch_norm | paddle/fluid/operators/batch_norm_op.cc | 1 | paddle/phi/kernels/cpu/batch_norm_kernel.cc<br />paddle/phi/kernels/gpu/batch_norm_kernel.cu<br />paddle/phi/kernels/onednn/batch_norm_kernel.cc<br />paddle/phi/kernels/xpu/batch_norm_kernel.cc |
| 15 | beam_search | paddle/fluid/operators/beam_search_op.cc<br />paddle/fluid/operators/beam_search_op.cu.cc<br />paddle/fluid/operators/beam_search_op_xpu.cc |  |  |
| 16 | beam_search_decode | paddle/fluid/operators/beam_search_decode_op.cc<br />paddle/fluid/operators/beam_search_decode_op.cu.cc<br />paddle/fluid/operators/beam_search_decode_op_xpu.cc |  |  |
| 17 | bernoulli_p | paddle/fluid/operators/prim_ops/bernoulli_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 18 | bicubic_interp | paddle/fluid/operators/interpolate_op.cc | 1 | paddle/phi/kernels/cpu/interpolate_kernel.cc<br />paddle/phi/kernels/gpu/interpolate_kernel.cu |
| 19 | bilateral_slice | paddle/fluid/operators/bilateral_slice_op.cc<br />paddle/fluid/operators/bilateral_slice_op.cu | 3 | python/paddle/incubate/layers/nn.py |
| 20 | bilinear_interp | paddle/fluid/operators/interpolate_op.cc | 1 | paddle/phi/kernels/cpu/interpolate_kernel.cc<br />paddle/phi/kernels/gpu/interpolate_kernel.cu<br />paddle/phi/kernels/onednn/interpolate_kernel.cc<br />paddle/phi/kernels/xpu/interpolate_kernel.cc |
| 21 | bipartite_match | paddle/fluid/operators/detection/bipartite_match_op.cc | 2 | test/legacy_test/test_bipartite_match_op.py |
| 22 | box_clip | paddle/fluid/operators/detection/box_clip_op.cc<br />paddle/fluid/operators/detection/box_clip_op.cu | 2 | test/legacy_test/test_box_clip_op.py |
| 23 | box_decoder_and_assign | paddle/fluid/operators/detection/box_decoder_and_assign_op.cc<br />paddle/fluid/operators/detection/box_decoder_and_assign_op.cu | 2 | test/legacy_test/test_box_decoder_and_assign_op.py |
| 24 | bpr_loss | paddle/fluid/operators/bpr_loss_op.cc | 2 | test/legacy_test/test_bpr_loss_op.py |
| 25 | broadcast_p | paddle/fluid/operators/prim_ops/broadcast_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 26 | c_allgather | paddle/fluid/operators/collective/c_allgather_op.cc<br />paddle/fluid/operators/collective/c_allgather_op.cu.cc<br />paddle/fluid/operators/collective/c_allgather_op_xpu.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 27 | c_allreduce_avg | paddle/fluid/operators/collective/c_allreduce_avg_op.cc<br />paddle/fluid/operators/collective/c_allreduce_avg_op.cu.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 28 | c_allreduce_max | paddle/fluid/operators/collective/c_allreduce_max_op.cc<br />paddle/fluid/operators/collective/c_allreduce_max_op.cu.cc<br />paddle/fluid/operators/collective/c_allreduce_max_op_xpu.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 29 | c_allreduce_min | paddle/fluid/operators/collective/c_allreduce_min_op.cc<br />paddle/fluid/operators/collective/c_allreduce_min_op.cu.cc<br />paddle/fluid/operators/collective/c_allreduce_min_op_xpu.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 30 | c_allreduce_prod | paddle/fluid/operators/collective/c_allreduce_prod_op.cc<br />paddle/fluid/operators/collective/c_allreduce_prod_op.cu.cc<br />paddle/fluid/operators/collective/c_allreduce_prod_op_xpu.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 31 | c_allreduce_sum | paddle/fluid/operators/collective/c_allreduce_sum_op.cc<br />paddle/fluid/operators/collective/c_allreduce_sum_op.cu.cc<br />paddle/fluid/operators/collective/c_allreduce_sum_op_xpu.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 32 | c_broadcast | paddle/fluid/operators/collective/c_broadcast_op.cc<br />paddle/fluid/operators/collective/c_broadcast_op.cu.cc<br />paddle/fluid/operators/collective/c_broadcast_op_xpu.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 33 | c_comm_init | paddle/fluid/operators/collective/c_comm_init_op.cc | 3 | python/paddle/hapi/model.py<br />python/paddle/incubate/optimizer/distributed_fused_lamb.py<br />python/paddle/distributed/ps/utils/collective_transpiler.py |
| 34 | c_comm_init_all | paddle/fluid/operators/collective/c_comm_init_all_op.cc<br />paddle/fluid/operators/collective/c_comm_init_all_op.cu.cc<br />paddle/fluid/operators/collective/c_comm_init_all_op_xpu.cc | 3 | python/paddle/distributed/ps/utils/collective_transpiler.py<br />python/paddle/distributed/fleet/meta_optimizers/sharding_optimizer.py<br />python/paddle/distributed/transpiler/collective.py |
| 35 | c_comm_init_multitrainer | paddle/fluid/operators/collective/c_comm_init_multitrainer_op.cc | 3 | python/paddle/distributed/ps/utils/collective_transpiler.py<br />python/paddle/distributed/fleet/meta_optimizers/sharding_optimizer.py<br />python/paddle/distributed/transpiler/collective.py |
| 36 | c_concat | paddle/fluid/operators/collective/c_concat_op.cc<br />paddle/fluid/operators/collective/c_concat_op.cu.cc<br />paddle/fluid/operators/collective/c_concat_op_xpu.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 37 | c_embedding | paddle/fluid/operators/collective/c_embedding_op.cc | 1 | paddle/phi/kernels/cpu/c_embedding_kernel.cc<br />paddle/phi/kernels/custom/c_embedding_kernel.cc<br />paddle/phi/kernels/gpu/c_embedding_kernel.cu<br />paddle/phi/kernels/xpu/c_embedding_kernel.cc |
| 38 | c_gen_bkcl_id | paddle/fluid/operators/collective/c_gen_bkcl_id_op.cc | 3 | python/paddle/hapi/model.py<br />python/paddle/incubate/optimizer/distributed_fused_lamb.py<br />python/paddle/distributed/ps/utils/collective_transpiler.py |
| 39 | c_gen_nccl_id | paddle/fluid/operators/collective/c_gen_nccl_id_op.cc | 3 | python/paddle/hapi/model.py<br />python/paddle/incubate/optimizer/distributed_fused_lamb.py<br />python/paddle/distributed/ps/utils/collective_transpiler.py |
| 40 | c_gen_xccl_id | paddle/fluid/operators/collective/c_gen_xccl_id_op.cc | 3 | python/paddle/hapi/model.py<br />python/paddle/incubate/optimizer/distributed_fused_lamb.py<br />python/paddle/distributed/ps/utils/collective_transpiler.py |
| 41 | c_identity | paddle/fluid/operators/collective/c_identity_op.cc | 1 | paddle/phi/kernels/cpu/c_identity_kernel.cc<br />paddle/phi/kernels/gpu/c_identity_kernel.cu<br />paddle/phi/kernels/xpu/c_identity_kernel.cc |
| 42 | c_reduce_avg | paddle/fluid/operators/collective/c_reduce_avg_op.cc<br />paddle/fluid/operators/collective/c_reduce_avg_op.cu.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 43 | c_reduce_max | paddle/fluid/operators/collective/c_reduce_max_op.cc<br />paddle/fluid/operators/collective/c_reduce_max_op.cu.cc<br />paddle/fluid/operators/collective/c_reduce_max_op_xpu.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 44 | c_reduce_min | paddle/fluid/operators/collective/c_reduce_min_op.cc<br />paddle/fluid/operators/collective/c_reduce_min_op.cu.cc<br />paddle/fluid/operators/collective/c_reduce_min_op_xpu.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 45 | c_reduce_prod | paddle/fluid/operators/collective/c_reduce_prod_op.cc<br />paddle/fluid/operators/collective/c_reduce_prod_op.cu.cc<br />paddle/fluid/operators/collective/c_reduce_prod_op_xpu.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 46 | c_reduce_sum | paddle/fluid/operators/collective/c_reduce_sum_op.cc<br />paddle/fluid/operators/collective/c_reduce_sum_op.cu.cc<br />paddle/fluid/operators/collective/c_reduce_sum_op_xpu.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 47 | c_reducescatter | paddle/fluid/operators/collective/c_reducescatter_op.cc<br />paddle/fluid/operators/collective/c_reducescatter_op.cu.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 48 | c_scatter | paddle/fluid/operators/collective/c_scatter_op.cc<br />paddle/fluid/operators/collective/c_scatter_op.cu.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 49 | c_softmax_with_cross_entropy | paddle/fluid/operators/collective/c_softmax_with_cross_entropy_op.cc<br />paddle/fluid/operators/collective/c_softmax_with_cross_entropy_op.cu<br />paddle/fluid/operators/collective/c_softmax_with_cross_entropy_op_xpu.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 50 | c_split | paddle/fluid/operators/collective/c_split_op.cc | 1 | paddle/phi/kernels/cpu/c_split_kernel.cc<br />paddle/phi/kernels/gpu/c_split_kernel.cu<br />paddle/phi/kernels/xpu/c_split_kernel.cc |
| 51 | c_sync_calc_stream | paddle/fluid/operators/collective/c_sync_calc_stream_op.cc<br />paddle/fluid/operators/collective/c_sync_calc_stream_op.cu.cc<br />paddle/fluid/operators/collective/c_sync_calc_stream_op_xpu.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 52 | c_sync_comm_stream | paddle/fluid/operators/collective/c_sync_comm_stream_op.cc<br />paddle/fluid/operators/collective/c_sync_comm_stream_op.cu.cc<br />paddle/fluid/operators/collective/c_sync_comm_stream_op_xpu.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 53 | c_wait_comm | paddle/fluid/operators/collective/c_wait_comm_op.cc | 3 | python/paddle/distributed/passes/auto_parallel_data_parallel_optimization.py |
| 54 | c_wait_compute | paddle/fluid/operators/collective/c_wait_compute_op.cc | 3 | python/paddle/distributed/passes/auto_parallel_data_parallel_optimization.py |
| 55 | cast | paddle/fluid/operators/cast_op.cc | 1 | paddle/phi/kernels/cpu/cast_kernel.cc<br />paddle/phi/kernels/gpu/cast_kernel.cu<br />paddle/phi/kernels/onednn/cast_kernel.cc<br />paddle/phi/kernels/xpu/cast_kernel.cc |
| 56 | cast_p | paddle/fluid/operators/prim_ops/cast_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 57 | channel_shuffle | paddle/fluid/operators/channel_shuffle_op.cc | 1 | paddle/phi/kernels/cpu/channel_shuffle_kernel.cc<br />paddle/phi/kernels/gpu/channel_shuffle_kernel.cu |
| 58 | check_memory_continue | paddle/fluid/operators/check_memory_continue_op.cc | 1 | paddle/phi/kernels/check_memory_continue_kernel.cc |
| 59 | chunk_eval | paddle/fluid/operators/chunk_eval_op.cc | 2 | test/legacy_test/test_chunk_eval_op.py<br />test/dygraph_to_static/test_lac.py |
| 60 | cinn_instruction_run | paddle/fluid/operators/cinn/cinn_instruction_run_op.cc<br />paddle/fluid/operators/cinn/cinn_instruction_run_op.cu.cc | 2 | test/cpp/fluid/cinn/cinn_launch_op_test.cc<br />test/cpp/fluid/cinn/cinn_launch_context_test.cc<br />test/cpp/fluid/cinn/cinn_instruction_run_op_test.cc |
| 61 | cinn_launch | paddle/fluid/operators/cinn/cinn_launch_op.cc<br />paddle/fluid/operators/cinn/cinn_launch_op.cu.cc | 3 | python/paddle/base/framework.py |
| 62 | class_center_sample | paddle/fluid/operators/class_center_sample_op.cu | 1 | paddle/phi/kernels/cpu/class_center_sample_kernel.cc |
| 63 | clear_float_status | paddle/fluid/operators/amp/clear_float_status_op.cc | 3 | python/paddle/incubate/optimizer/pipeline.py |
| 64 | collect_fpn_proposals | paddle/fluid/operators/detection/collect_fpn_proposals_op.cc<br />paddle/fluid/operators/detection/collect_fpn_proposals_op.cu | 2 | test/legacy_test/test_collect_fpn_proposals_op.py |
| 65 | concat_p | paddle/fluid/operators/prim_ops/concat_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 66 | conditional_block | paddle/fluid/operators/controlflow/conditional_block_op.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 67 | conditional_block_infer | paddle/fluid/operators/controlflow/conditional_block_infer_op.cc |  |  |
| 68 | conv2d_inception_fusion | paddle/fluid/operators/fused/fusion_conv_inception_op.cc<br />paddle/fluid/operators/fused/fusion_conv_inception_op.cu |  |  |
| 69 | copy_cross_scope | paddle/fluid/operators/copy_cross_scope_op.cc |  |  |
| 70 | correlation | paddle/fluid/operators/correlation_op.cc<br />paddle/fluid/operators/correlation_op.cu | 3 | python/paddle/incubate/layers/nn.py |
| 71 | cos_p | paddle/fluid/operators/prim_ops/cos_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 72 | create_ctr_reader | paddle/fluid/operators/reader/create_ctr_reader_op.cc |  |  |
| 73 | create_custom_reader | paddle/fluid/operators/reader/create_custom_reader_op.cc |  |  |
| 74 | create_py_reader | paddle/fluid/operators/reader/create_py_reader_op.cc | 3 | python/paddle/static/amp/fp16_utils.py<br />python/paddle/static/amp/bf16/amp_utils.py<br />python/paddle/base/reader.py |
| 75 | crf_decoding | paddle/fluid/operators/crf_decoding_op.cc | 2 | test/legacy_test/test_crf_decoding_op.py<br />test/dygraph_to_static/test_lac.py |
| 76 | crop | paddle/fluid/operators/crop_op.cc | 1 | paddle/phi/kernels/cpu/crop_kernel.cc<br />paddle/phi/kernels/gpu/crop_kernel.cu |
| 77 | cross_entropy | paddle/fluid/operators/cross_entropy_op.cc<br />paddle/fluid/operators/cross_entropy_op.cu | 2 | test/legacy_test/test_cross_entropy_op.py |
| 78 | cross_entropy2 | paddle/fluid/operators/cross_entropy_op.cc<br />paddle/fluid/operators/cross_entropy_op.cu | 2 | test/legacy_test/test_cross_entropy2_op.py |
| 79 | ctc_align | paddle/fluid/operators/ctc_align_op.cc<br />paddle/fluid/operators/ctc_align_op.cu | 2 | test/legacy_test/test_ctc_align.py |
| 80 | cudnn_lstm | paddle/fluid/operators/cudnn_lstm_op.cc | 1 | paddle/phi/kernels/cpu/cudnn_lstm_kernel.cc<br />paddle/phi/kernels/gpu/cudnn_lstm_kernel.cu |
| 81 | cvm | paddle/fluid/operators/cvm_op.cc<br />paddle/fluid/operators/cvm_op.cu | 3 | python/paddle/static/nn/common.py<br />python/paddle/distributed/passes/ps_trainer_pass.py |
| 82 | data_norm | paddle/fluid/operators/data_norm_op.cc<br />paddle/fluid/operators/data_norm_op.cu | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 83 | decayed_adagrad | paddle/fluid/operators/optimizers/decayed_adagrad_op.cc | 1 | paddle/phi/kernels/cpu/decayed_adagrad_kernel.cc<br />paddle/phi/kernels/gpu/decayed_adagrad_kernel.cu |
| 84 | deformable_conv_v1 | paddle/fluid/operators/deformable_conv_v1_op.cc | 3 | python/paddle/static/nn/common.py<br />python/paddle/vision/ops.py |
| 85 | deformable_psroi_pooling | paddle/fluid/operators/deformable_psroi_pooling_op.cc<br />paddle/fluid/operators/deformable_psroi_pooling_op.cu | 2 | test/white_list/op_accuracy_white_list.py |
| 86 | delete_var | paddle/fluid/operators/delete_var_op.cc | 3 | python/paddle/distributed/io.py |
| 87 | density_prior_box | paddle/fluid/operators/detection/density_prior_box_op.cc<br />paddle/fluid/operators/detection/density_prior_box_op.cu | 2 | test/legacy_test/test_density_prior_box_op.py |
| 88 | depend | paddle/fluid/operators/controlflow/depend_op.cc | 3 | python/paddle/distributed/auto_parallel/static/utils.py<br />python/paddle/distributed/fleet/meta_optimizers/raw_program_optimizer.py |
| 89 | dequantize | paddle/fluid/operators/dequantize_op.cc | 1 | paddle/phi/kernels/onednn/dequantize_kernel.cc |
| 90 | dequantize_abs_max | paddle/fluid/operators/dequantize_abs_max_op.cc<br />paddle/fluid/operators/dequantize_abs_max_op.cu | 2 | test/legacy_test/test_dequantize_abs_max_op.py |
| 91 | dequantize_linear | paddle/fluid/operators/quantize_linear_op.cc | 1 | paddle/phi/kernels/cpu/quantize_linear_kernel.cc<br />paddle/phi/kernels/gpu/quantize_linear_kernel.cu |
| 92 | dequantize_log | paddle/fluid/operators/dequantize_log_op.cc<br />paddle/fluid/operators/dequantize_log_op.cu | 2 | test/legacy_test/test_dequantize_log_op.py |
| 93 | dequeue | paddle/fluid/operators/dequeue_op.cc | 2 | test/legacy_test/test_queue.py |
| 94 | detection_map | paddle/fluid/operators/detection_map_op.cc | 2 | test/legacy_test/test_detection_map_op.py |
| 95 | dgc | paddle/fluid/operators/dgc_op.cc | 1 | paddle/phi/kernels/gpu/dgc_kernel.cu |
| 96 | dgc_clip_by_norm | paddle/fluid/operators/dgc_clip_by_norm_op.cc<br />paddle/fluid/operators/dgc_clip_by_norm_op.cu | 3 | python/paddle/distributed/fleet/meta_optimizers/dgc_optimizer.py |
| 97 | dgc_momentum | paddle/fluid/operators/optimizers/dgc_momentum_op.cc | 1 | paddle/phi/kernels/cpu/dgc_momentum_kernel.cc<br />paddle/phi/kernels/gpu/dgc_momentum_kernel.cu |
| 98 | distribute_fpn_proposals | paddle/fluid/operators/detection/distribute_fpn_proposals_op.cc | 1 | paddle/phi/kernels/cpu/distribute_fpn_proposals_kernel.cc<br />paddle/phi/kernels/gpu/distribute_fpn_proposals_kernel.cu<br />paddle/phi/kernels/xpu/distribute_fpn_proposals_kernel.cc |
| 99 | distributed_fused_lamb | paddle/fluid/operators/optimizers/distributed_fused_lamb_op.cc<br />paddle/fluid/operators/optimizers/distributed_fused_lamb_op.cu | 3 | python/paddle/incubate/optimizer/distributed_fused_lamb.py |
| 100 | distributed_fused_lamb_init | paddle/fluid/operators/optimizers/distributed_fused_lamb_init_op.cc | 1 | paddle/phi/kernels/fusion/cpu/distributed_fused_lamb_init_kernel.cc<br />paddle/phi/kernels/fusion/gpu/distributed_fused_lamb_init_kernel.cu |
| 101 | distributed_lookup_table | paddle/fluid/operators/pscore/distributed_lookup_table_op.cc<br />paddle/fluid/operators/pscore/distributed_lookup_table_op.cu.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 102 | distributed_push_sparse | paddle/fluid/operators/pscore/distributed_push_sparse_op.cc<br />paddle/fluid/operators/pscore/distributed_push_sparse_op.cu.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 103 | div_p | paddle/fluid/operators/prim_ops/div_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py<br />python/paddle/incubate/autograd/primreg.py |
| 104 | dlnne_engine | paddle/fluid/operators/dlnne/dlnne_engine_op.cc | 2 | test/cpp/fluid/dlnne/dlnne_engine_op_test.cc |
| 105 | dpsgd | paddle/fluid/operators/optimizers/dpsgd_op.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 106 | dropout | paddle/fluid/operators/dropout_op.cc | 1 | paddle/phi/kernels/cpu/dropout_kernel.cc<br />paddle/phi/kernels/gpu/dropout_kernel.cu<br />paddle/phi/kernels/xpu/dropout_kernel.cc |
| 107 | dropout_nd | paddle/fluid/operators/dropout_op.cc | 1 | paddle/phi/kernels/cpu/dropout_kernel.cc<br />paddle/phi/kernels/gpu/dropout_kernel.cu |
| 108 | elementwise_add | paddle/fluid/operators/elementwise/elementwise_add_op.cc | 3 | python/paddle/tensor/math.py<br />python/paddle/static/nn/metric.py<br />python/paddle/static/quantization/quantization_pass.py |
| 109 | elementwise_div | paddle/fluid/operators/elementwise/elementwise_div_op.cc | 3 | python/paddle/tensor/math.py<br />python/paddle/tensor/linalg.py<br />python/paddle/base/framework.py |
| 110 | elementwise_mul | paddle/fluid/operators/elementwise/elementwise_mul_op.cc | 3 | python/paddle/tensor/math.py<br />python/paddle/tensor/linalg.py<br />python/paddle/static/nn/metric.py |
| 111 | elementwise_sub | paddle/fluid/operators/elementwise/elementwise_sub_op.cc | 3 | python/paddle/tensor/math.py<br />python/paddle/static/nn/metric.py<br />python/paddle/base/framework.py |
| 112 | enqueue | paddle/fluid/operators/enqueue_op.cc | 2 | test/legacy_test/test_queue.py |
| 113 | eq_p | paddle/fluid/operators/prim_ops/eq_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 114 | erf_p | paddle/fluid/operators/prim_ops/erf_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 115 | exp_p | paddle/fluid/operators/prim_ops/exp_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 116 | expand | paddle/fluid/operators/expand_op.cc | 1 | paddle/phi/kernels/cpu/expand_kernel.cc<br />paddle/phi/kernels/gpu/expand_kernel.cu<br />paddle/phi/kernels/onednn/expand_kernel.cc<br />paddle/phi/kernels/xpu/expand_kernel.cc |
| 117 | fake_channel_wise_dequantize_max_abs | paddle/fluid/operators/fake_dequantize_op.cc<br />paddle/fluid/operators/fake_dequantize_op.cu | 3 | python/paddle/static/quantization/quantization_pass.py |
| 118 | fake_channel_wise_quantize_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 119 | fake_channel_wise_quantize_dequantize_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 120 | fake_dequantize_max_abs | paddle/fluid/operators/fake_dequantize_op.cc<br />paddle/fluid/operators/fake_dequantize_op.cu | 3 | python/paddle/static/quantization/quantization_pass.py<br />python/paddle/static/quantization/quant_int8_mkldnn_pass.py |
| 121 | fake_init | paddle/fluid/operators/pscore/fake_init_op.cc | 3 | python/paddle/incubate/distributed/fleet/parameter_server/ir/trainer_pass.py<br />python/paddle/distributed/passes/ps_trainer_pass.py<br />python/paddle/distributed/transpiler/distribute_transpiler.py |
| 122 | fake_quantize_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 123 | fake_quantize_dequantize_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 124 | fake_quantize_dequantize_moving_average_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 125 | fake_quantize_moving_average_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 126 | fake_quantize_range_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 127 | faster_tokenizer | paddle/fluid/operators/string/faster_tokenizer_op.cc | 2 | test/tokenizer/test_faster_tokenizer_op.py |
| 128 | feed | paddle/fluid/operators/controlflow/feed_op.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 129 | fetch | paddle/fluid/operators/controlflow/fetch_op.cc | 1 | paddle/phi/kernels/cpu/fetch_kernel.cc |
| 130 | fetch_barrier | paddle/fluid/operators/pscore/fetch_barrier_op.cc | 3 | python/paddle/incubate/distributed/fleet/parameter_server/ir/pserver_pass.py<br />python/paddle/incubate/distributed/fleet/parameter_server/ir/trainer_pass.py<br />python/paddle/incubate/nn/layer/io.py |
| 131 | fetch_v2 | paddle/fluid/operators/controlflow/fetch_v2_op.cc | 3 | python/paddle/distributed/passes/pass_utils.py |
| 132 | fill | paddle/fluid/operators/fill_op.cc | 1 | paddle/phi/kernels/cpu/fill_kernel.cc<br />paddle/phi/kernels/gpu/fill_kernel.cu<br />paddle/phi/kernels/xpu/fill_kernel.cc |
| 133 | fill_constant | paddle/fluid/operators/fill_constant_op.cc | 3 | python/paddle/tensor/creation.py<br />python/paddle/base/layers/math_op_patch.py<br />python/paddle/incubate/optimizer/distributed_fused_lamb.py |
| 134 | fill_constant_batch_size_like | paddle/fluid/operators/fill_constant_batch_size_like_op.cc | 3 | python/paddle/static/nn/metric.py<br />python/paddle/base/layers/math_op_patch.py<br />python/paddle/distributed/auto_parallel/static/cost/base_cost.py |
| 135 | fill_constant_p | paddle/fluid/operators/prim_ops/fill_constant_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 136 | fill_zeros_like | paddle/fluid/operators/fill_zeros_like_op.cc<br />paddle/fluid/operators/fill_zeros_like_op.cu.cc | 2 | test/legacy_test/test_fill_zeros_like_op.py<br />test/autograd/test_orig2prim.py |
| 137 | fill_zeros_like2 | paddle/fluid/operators/fill_zeros_like_op.cc<br />paddle/fluid/operators/fill_zeros_like_op.cu.cc | 2 | test/legacy_test/test_fill_zeros_like2_op.py |
| 138 | flatten2 | paddle/fluid/operators/flatten_op.cc | 2 | test/xpu/test_flatten2_op_xpu.py<br />test/legacy_test/test_flatten2_op.py<br />test/mkldnn/test_flatten_mkldnn_op.py |
| 139 | fsp | paddle/fluid/operators/fsp_op.cc<br />paddle/fluid/operators/fsp_op.cu | 2 | test/legacy_test/test_fsp_op.py |
| 140 | ftrl | paddle/fluid/operators/optimizers/ftrl_op.cc<br />paddle/fluid/operators/optimizers/ftrl_op.cu | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 141 | fused_adam | paddle/fluid/operators/fused/fused_adam_op.cc | 1 | paddle/phi/kernels/cpu/fused_adam_kernel.cc<br />paddle/phi/kernels/gpu/fused_adam_kernel.cu |
| 142 | fused_attention | paddle/fluid/operators/fused/fused_attention_op.cc<br />paddle/fluid/operators/fused/fused_attention_op.cu | 1 | paddle/phi/kernels/xpu/fused_attention_kernel.cc |
| 143 | fused_batch_norm_act | paddle/fluid/operators/fused/fused_bn_activation_op.cc | 1 | paddle/phi/kernels/fusion/gpu/fused_bn_activation_kernel.cu |
| 144 | fused_bn_add_activation | paddle/fluid/operators/fused/fused_bn_add_activation_op.cc | 1 | paddle/phi/kernels/fusion/gpu/fused_bn_add_activation_kernel.cu |
| 145 | fused_conv2d | paddle/fluid/operators/fused/fused_conv2d_op.cc | 1 | paddle/phi/kernels/fusion/onednn/fused_conv_kernel.cc |
| 146 | fused_conv3d | paddle/fluid/operators/fused/fused_conv2d_op.cc | 1 | paddle/phi/kernels/fusion/onednn/fused_conv_kernel.cc |
| 147 | fused_elementwise_add | paddle/fluid/operators/fused/fused_elementwise_op.cc | 1 | paddle/phi/kernels/fusion/onednn/fused_elementwise_kernel.cc |
| 148 | fused_elementwise_div | paddle/fluid/operators/fused/fused_elementwise_op.cc | 1 | paddle/phi/kernels/fusion/onednn/fused_elementwise_kernel.cc |
| 149 | fused_elementwise_mul | paddle/fluid/operators/fused/fused_elementwise_op.cc | 1 | paddle/phi/kernels/fusion/onednn/fused_elementwise_kernel.cc |
| 150 | fused_elementwise_sub | paddle/fluid/operators/fused/fused_elementwise_op.cc | 1 | paddle/phi/kernels/fusion/onednn/fused_elementwise_kernel.cc |
| 151 | fused_elemwise_activation | paddle/fluid/operators/fused/fused_elemwise_activation_op.cc<br />paddle/fluid/operators/fused/fused_elemwise_activation_op.cu | 2 | test/legacy_test/test_fused_elemwise_activation_op.py |
| 152 | fused_elemwise_add_activation | paddle/fluid/operators/fused/fused_elemwise_activation_op.cc<br />paddle/fluid/operators/fused/fused_elemwise_activation_op.cu | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 153 | fused_embedding_fc_lstm | paddle/fluid/operators/fused/fused_embedding_fc_lstm_op.cc | 2 | test/legacy_test/test_fused_embedding_fc_lstm_op.py |
| 154 | fused_embedding_seq_pool | paddle/fluid/operators/fused/fused_embedding_seq_pool_op.cc | 3 | python/paddle/incubate/layers/nn.py |
| 155 | fused_feedforward | paddle/fluid/operators/fused/fused_feedforward_op.cc<br />paddle/fluid/operators/fused/fused_feedforward_op.cu | 1 | paddle/phi/kernels/fusion/xpu/fused_feedforward_kernel.cc |
| 156 | fused_gate_attention | paddle/fluid/operators/fused/fused_gate_attention_op.cc<br />paddle/fluid/operators/fused/fused_gate_attention_op.cu | 2 | test/legacy_test/test_fused_gate_attention_op.py |
| 157 | fused_gemm_epilogue | paddle/fluid/operators/fused/fused_gemm_epilogue_op.cc | 1 | paddle/phi/kernels/fusion/gpu/fused_gemm_epilogue_kernel.cu<br />paddle/phi/kernels/fusion/xpu/fused_gemm_epilogue_kernel.cc |
| 158 | fused_matmul | paddle/fluid/operators/fused/fused_matmul_op.cc | 1 | paddle/phi/kernels/fusion/onednn/fused_matmul_kernel.cc |
| 159 | fused_multi_transformer | paddle/fluid/operators/fused/fused_multi_transformer_op.cc<br />paddle/fluid/operators/fused/fused_multi_transformer_op.cu | 3 | paddle/phi/api/yaml/legacy_ops.yaml |
| 160 | fused_multi_transformer_int8 | paddle/fluid/operators/fused/fused_multi_transformer_int8_op.cc<br />paddle/fluid/operators/fused/fused_multi_transformer_int8_op.cu | 2 | test/legacy_test/test_fused_multi_transformer_int8_op.py |
| 161 | fused_seqpool_cvm | paddle/fluid/operators/fused/fused_seqpool_cvm_op.cc<br />paddle/fluid/operators/fused/fused_seqpool_cvm_op.cu | 3 | python/paddle/incubate/layers/nn.py |
| 162 | fused_softmax_mask | paddle/fluid/operators/fused_softmax_mask_op.cc | 1 | paddle/phi/kernels/fusion/cpu/fused_softmax_mask_kernel.cc<br />paddle/phi/kernels/fusion/gpu/fused_softmax_mask_kernel.cu<br />paddle/phi/kernels/fusion/xpu/fused_softmax_mask_kernel.cc |
| 163 | fused_softmax_mask_upper_triangle | paddle/fluid/operators/fused_softmax_mask_upper_triangle_op.cc | 1 | paddle/phi/kernels/fusion/cpu/fused_softmax_mask_upper_triangle_kernel.cc<br />paddle/phi/kernels/fusion/gpu/fused_softmax_mask_upper_triangle_kernel.cu |
| 164 | fused_softplus | paddle/fluid/operators/fused/fused_softplus_op.cc | 1 | paddle/phi/kernels/fusion/onednn/fused_softplus_kernel.cc |
| 165 | fused_token_prune | paddle/fluid/operators/fused_token_prune_op.cc<br />paddle/fluid/operators/fused_token_prune_op.cu | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 166 | fused_transpose | paddle/fluid/operators/fused/fused_transpose_op.cc | 1 | paddle/phi/kernels/fusion/onednn/fused_transpose_kernel.cc |
| 167 | fusion_group | paddle/fluid/operators/fused/fusion_group_op.cc | 1 | paddle/phi/kernels/fusion/gpu/fusion_group_kernel.cu |
| 168 | fusion_lstm | paddle/fluid/operators/fused/fusion_lstm_op.cc<br />paddle/fluid/operators/fused/mkldnn/fusion_lstm_mkldnn_op.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 169 | fusion_seqpool_concat | paddle/fluid/operators/fused/fusion_seqpool_concat_op.cc | 2 | test/legacy_test/test_fusion_seqpool_concat_op.py |
| 170 | fusion_seqpool_cvm_concat | paddle/fluid/operators/fused/fusion_seqpool_cvm_concat_op.cc | 2 | test/legacy_test/test_fusion_seqpool_cvm_concat_op.py |
| 171 | gather_p | paddle/fluid/operators/prim_ops/gather_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 172 | ge_p | paddle/fluid/operators/prim_ops/ge_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 173 | gen_bkcl_id | paddle/fluid/operators/collective/gen_bkcl_id_op.cc | 2 | test/xpu/test_gen_bkcl_id_op.py |
| 174 | gen_nccl_id | paddle/fluid/operators/collective/gen_nccl_id_op.cc | 3 | python/paddle/distributed/transpiler/distribute_transpiler.py |
| 175 | generate_mask_labels | paddle/fluid/operators/detection/generate_mask_labels_op.cc |  |  |
| 176 | generate_proposal_labels | paddle/fluid/operators/detection/generate_proposal_labels_op.cc | 2 | test/legacy_test/test_generate_proposal_labels_op.py |
| 177 | generate_proposals | paddle/fluid/operators/detection/generate_proposals_op.cc | 1 | paddle/phi/kernels/cpu/generate_proposals_kernel.cc<br />paddle/phi/kernels/gpu/generate_proposals_kernel.cu<br />paddle/phi/kernels/xpu/generate_proposals_kernel.cc |
| 178 | get_float_status | paddle/fluid/operators/amp/get_float_status_op.cc |  |  |
| 179 | get_places | paddle/fluid/operators/controlflow/get_places_op.cc |  |  |
| 180 | get_tensor_from_selected_rows | paddle/fluid/operators/get_tensor_from_selected_rows_op.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 181 | global_gather | paddle/fluid/operators/collective/global_gather_op.cc<br />paddle/fluid/operators/collective/global_gather_op.cu.cc | 3 | python/paddle/distributed/utils/moe_utils.py |
| 182 | global_scatter | paddle/fluid/operators/collective/global_scatter_op.cc<br />paddle/fluid/operators/collective/global_scatter_op.cu.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 183 | grad_add | paddle/fluid/operators/elementwise/elementwise_add_op.cc | 1 | paddle/phi/kernels/cpu/elementwise_add_kernel.cc<br />paddle/phi/kernels/kps/elementwise_kernel.cu<br />paddle/phi/kernels/xpu/elementwise_add_kernel.cc |
| 184 | gru | paddle/fluid/operators/gru_op.cc<br />paddle/fluid/operators/gru_op.cu.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 185 | gru_unit | paddle/fluid/operators/gru_unit_op.cc<br />paddle/fluid/operators/gru_unit_op.cu | 2 | test/legacy_test/test_gru_unit_op.py |
| 186 | gt_p | paddle/fluid/operators/prim_ops/gt_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 187 | hash | paddle/fluid/operators/hash_op.cc | 2 | test/legacy_test/test_hash_op.py |
| 188 | heter_listen_and_serv | paddle/fluid/operators/pscore/heter_listen_and_serv_op.cc | 3 | python/paddle/incubate/distributed/fleet/parameter_server/ir/trainer_pass.py<br />python/paddle/distributed/passes/ps_trainer_pass.py |
| 189 | hierarchical_sigmoid | paddle/fluid/operators/hierarchical_sigmoid_op.cc | 3 | python/paddle/nn/functional/loss.py |
| 190 | hinge_loss | paddle/fluid/operators/hinge_loss_op.cc | 2 | test/legacy_test/test_hinge_loss_op.py |
| 191 | im2sequence | paddle/fluid/operators/im2sequence_op.cc | 2 | test/legacy_test/test_im2sequence_op.py<br />test/ir/inference/test_seqpool_cvm_concat_fuse_pass_py.py<br />test/ir/inference/test_mul_gru_fuse_pass.py |
| 192 | increment | paddle/fluid/operators/increment_op.cc | 1 | paddle/phi/kernels/cpu/increment_kernel.cc<br />paddle/phi/kernels/gpu/increment_kernel.cu<br />paddle/phi/kernels/xpu/increment_kernel.cc |
| 193 | iou_similarity | paddle/fluid/operators/detection/iou_similarity_op.cc<br />paddle/fluid/operators/detection/iou_similarity_op.cu<br />paddle/fluid/operators/detection/iou_similarity_op_xpu.cc | 2 | test/xpu/test_iou_similarity_op_xpu.py<br />test/legacy_test/test_iou_similarity_op.py |
| 194 | ipu_runtime | paddle/fluid/operators/ipu/ipu_runtime_op.cc |  |  |
| 195 | isinf | paddle/fluid/operators/isfinite_op.cc | 1 | paddle/phi/kernels/cpu/isfinite_kernel.cc<br />paddle/phi/kernels/gpu/isfinite_kernel.cu |
| 196 | isnan | paddle/fluid/operators/isfinite_op.cc | 1 | paddle/phi/kernels/cpu/isfinite_kernel.cc<br />paddle/phi/kernels/gpu/isfinite_kernel.cu<br />paddle/phi/kernels/xpu/isfinite_kernel.cc |
| 197 | l1_norm | paddle/fluid/operators/l1_norm_op.cc | 3 | python/paddle/static/nn/metric.py |
| 198 | lars_momentum | paddle/fluid/operators/optimizers/lars_momentum_op.cc | 1 | paddle/phi/kernels/cpu/lars_momentum_kernel.cc<br />paddle/phi/kernels/gpu/lars_momentum_kernel.cu<br />paddle/phi/kernels/xpu/lars_momentum_kernel.cc |
| 199 | limit_by_capacity | paddle/fluid/operators/limit_by_capacity_op.cc | 1 | paddle/phi/kernels/cpu/limit_by_capacity_kernel.cc<br />paddle/phi/kernels/gpu/limit_by_capacity_kernel.cu |
| 200 | linear_chain_crf | paddle/fluid/operators/linear_chain_crf_op.cc | 2 | test/legacy_test/test_linear_chain_crf_op.py<br />test/dygraph_to_static/test_lac.py |
| 201 | linear_interp | paddle/fluid/operators/interpolate_op.cc | 1 | paddle/phi/kernels/cpu/interpolate_kernel.cc<br />paddle/phi/kernels/gpu/interpolate_kernel.cu |
| 202 | listen_and_serv | paddle/fluid/operators/pscore/listen_and_serv_op.cc | 3 | python/paddle/incubate/distributed/fleet/parameter_server/ir/pserver_pass.py<br />python/paddle/incubate/nn/layer/io.py<br />python/paddle/distributed/passes/ps_server_pass.py |
| 203 | lite_engine | paddle/fluid/operators/lite/lite_engine_op.cc | 2 | test/cpp/fluid/lite/lite_engine_op_test.cc |
| 204 | load | paddle/fluid/operators/load_op.cc | 3 | python/paddle/static/io.py<br />python/paddle/framework/io.py<br />python/paddle/incubate/distributed/fleet/utils.py |
| 205 | load_combine | paddle/fluid/operators/load_combine_op.cc<br />paddle/fluid/operators/load_combine_op.cu<br />paddle/fluid/operators/load_combine_op_xpu.cc | 3 | python/paddle/static/io.py<br />python/paddle/base/dygraph/tracer.py<br />python/paddle/jit/translated_layer.py |
| 206 | load_sr | paddle/fluid/operators/load_op.cc | 2 | test/cpp/fluid/save_load_op_test.cc |
| 207 | locality_aware_nms | paddle/fluid/operators/detection/locality_aware_nms_op.cc | 2 | test/legacy_test/test_locality_aware_nms_op.py |
| 208 | lod_array_length | paddle/fluid/operators/lod_array_length_op.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 209 | lod_rank_table | paddle/fluid/operators/lod_rank_table_op.cc |  |  |
| 210 | lod_reset | paddle/fluid/operators/lod_reset_op.cc<br />paddle/fluid/operators/lod_reset_op.cu | 3 | python/paddle/distributed/auto_parallel/static/reshard.py |
| 211 | lod_tensor_to_array | paddle/fluid/operators/lod_tensor_to_array_op.cc |  |  |
| 212 | log_loss | paddle/fluid/operators/log_loss_op_xpu.cc | 1 | paddle/phi/kernels/cpu/log_loss_kernel.cc<br />paddle/phi/kernels/gpu/log_loss_kernel.cu |
| 213 | log_p | paddle/fluid/operators/prim_ops/log_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 214 | logical_and | paddle/fluid/operators/controlflow/logicaland_op_xpu.cc | 1 | paddle/phi/kernels/cpu/logical_kernel.cc<br />paddle/phi/kernels/kps/logical_kernel.cu<br />paddle/phi/kernels/xpu/logical_kernel.cc |
| 215 | logical_or | paddle/fluid/operators/controlflow/logicalor_op_xpu.cc | 1 | paddle/phi/kernels/kps/logical_kernel.cu<br />paddle/phi/kernels/xpu/logical_kernel.cc |
| 216 | logicalnot | paddle/fluid/operators/controlflow/logicalnot_op_xpu.cc |  |  |
| 217 | logspace | paddle/fluid/operators/logspace_op.cc | 1 | paddle/phi/kernels/cpu/logspace_kernel.cc<br />paddle/phi/kernels/gpu/logspace_kernel.cu |
| 218 | logsumexp | paddle/fluid/operators/reduce_ops/logsumexp_op.cc | 1 | paddle/phi/kernels/cpu/logsumexp_kernel.cc<br />paddle/phi/kernels/gpu/logsumexp_kernel.cu |
| 219 | lookup_table | paddle/fluid/operators/lookup_table_op.cc | 3 | python/paddle/static/nn/common.py<br />python/paddle/incubate/distributed/fleet/utils.py<br />python/paddle/distributed/auto_parallel/static/operators/dist_embedding.py |
| 220 | lookup_table_dequant | paddle/fluid/operators/lookup_table_dequant_op.cc | 2 | test/legacy_test/test_lookup_table_dequant_op.py |
| 221 | lrn | paddle/fluid/operators/lrn_op.cc<br />paddle/fluid/operators/lrn_op.cu<br />paddle/fluid/operators/mkldnn/lrn_mkldnn_op.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 222 | lstm | paddle/fluid/operators/lstm_op.cc<br />paddle/fluid/operators/lstm_op.cu.cc | 3 | python/paddle/static/quantization/post_training_quantization.py<br />python/paddle/cost_model/static_op_benchmark.json |
| 223 | margin_cross_entropy | paddle/fluid/operators/margin_cross_entropy_op.cu | 1 | paddle/phi/kernels/cpu/margin_cross_entropy_kernel.cc |
| 224 | match_matrix_tensor | paddle/fluid/operators/match_matrix_tensor_op.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 225 | matmul | paddle/fluid/operators/matmul_op.cc | 1 | paddle/phi/kernels/cpu/matmul_kernel.cc<br />paddle/phi/kernels/gpu/matmul_kernel.cu<br />paddle/phi/kernels/onednn/matmul_kernel.cc<br />paddle/phi/kernels/xpu/matmul_kernel.cc |
| 226 | matmul_p | paddle/fluid/operators/prim_ops/matmul_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 227 | max_p | paddle/fluid/operators/prim_ops/max_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 228 | max_sequence_len | paddle/fluid/operators/max_sequence_len_op.cc |  |  |
| 229 | memcpy | paddle/fluid/operators/memcpy_op.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 230 | memcpy_d2h | paddle/fluid/operators/memcpy_d2h_op.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 231 | memcpy_h2d | paddle/fluid/operators/memcpy_h2d_op.cc | 3 | paddle/phi/api/yaml/legacy_ops.yaml |
| 232 | merge_lod_tensor | paddle/fluid/operators/merge_lod_tensor_op.cc |  |  |
| 233 | merge_lod_tensor_infer | paddle/fluid/operators/merge_lod_tensor_op.cc |  |  |
| 234 | mine_hard_examples | paddle/fluid/operators/detection/mine_hard_examples_op.cc | 2 | test/legacy_test/test_mine_hard_examples_op.py |
| 235 | minus | paddle/fluid/operators/minus_op.cc | 2 | test/legacy_test/test_minus_op.py |
| 236 | mish | paddle/fluid/operators/activation_op.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 237 | modified_huber_loss | paddle/fluid/operators/modified_huber_loss_op.cc<br />paddle/fluid/operators/modified_huber_loss_op.cu | 2 | test/legacy_test/test_modified_huber_loss_op.py |
| 238 | moe | paddle/fluid/operators/moe_op.cc | 1 | paddle/phi/kernels/fusion/cutlass/moe_kernel.cu |
| 239 | moving_average_abs_max_scale | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 240 | mp_allreduce_sum | paddle/fluid/operators/collective/mp_allreduce_sum_op.cc<br />paddle/fluid/operators/collective/mp_allreduce_sum_op.cu.cc<br />paddle/fluid/operators/collective/mp_allreduce_sum_op_xpu.cc | 3 | python/paddle/distributed/fleet/layers/mpu/mp_ops.py |
| 241 | mul | paddle/fluid/operators/mul_op.cc | 3 | python/paddle/static/nn/common.py<br />python/paddle/static/quantization/quantization_pass.py<br />python/paddle/static/quantization/quanter.py |
| 242 | mul_p | paddle/fluid/operators/prim_ops/mul_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 243 | multi_gru | paddle/fluid/operators/fused/mkldnn/multi_gru_mkldnn_op.cc<br />paddle/fluid/operators/fused/multi_gru_op.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 244 | multiclass_nms | paddle/fluid/operators/detection/multiclass_nms_op.cc | 2 | test/legacy_test/test_multiclass_nms_op.py<br />test/ir/inference/test_trt_convert_multiclass_nms.py |
| 245 | multiclass_nms2 | paddle/fluid/operators/detection/multiclass_nms_op.cc | 3 | python/paddle/incubate/layers/nn.py |
| 246 | ncclAllReduce | paddle/fluid/operators/nccl/nccl_op.cc<br />paddle/fluid/operators/nccl/nccl_op.cu.cc | 2 | test/cpp/fluid/nccl/nccl_op_test.cu.cc |
| 247 | ncclBcast | paddle/fluid/operators/nccl/nccl_op.cc<br />paddle/fluid/operators/nccl/nccl_op.cu.cc | 2 | test/cpp/fluid/nccl/nccl_op_test.cu.cc |
| 248 | ncclInit | paddle/fluid/operators/nccl/nccl_op.cc | 2 | test/cpp/fluid/nccl/nccl_op_test.cu.cc |
| 249 | ncclReduce | paddle/fluid/operators/nccl/nccl_op.cc<br />paddle/fluid/operators/nccl/nccl_op.cu.cc | 2 | test/cpp/fluid/nccl/nccl_op_test.cu.cc |
| 250 | nce | paddle/fluid/operators/nce_op.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 251 | ne_p | paddle/fluid/operators/prim_ops/ne_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 252 | nearest_interp | paddle/fluid/operators/interpolate_op.cc | 1 | paddle/phi/kernels/cpu/interpolate_kernel.cc<br />paddle/phi/kernels/gpu/interpolate_kernel.cu<br />paddle/phi/kernels/onednn/interpolate_kernel.cc<br />paddle/phi/kernels/xpu/interpolate_kernel.cc |
| 253 | nop | paddle/fluid/operators/nop_op.cc | 1 | paddle/phi/kernels/cpu/nop_kernel.cc<br />paddle/phi/kernels/gpu/nop_kernel.cu |
| 254 | number_count | paddle/fluid/operators/number_count_op.cc | 1 | paddle/phi/kernels/cpu/number_count_kernel.cc<br />paddle/phi/kernels/gpu/number_count_kernel.cu |
| 255 | op_name | paddle/fluid/operators/reader/reader_op_registry.h |  |  |
| 256 | p_send | paddle/fluid/operators/p_send_op.cc | 1 | paddle/phi/kernels/cpu/p_send_kernel.cc<br />paddle/phi/kernels/gpu/p_send_kernel.cu |
| 257 | p_send_array | paddle/fluid/operators/p_send_op.cc | 1 | paddle/phi/kernels/cpu/p_send_kernel.cc<br />paddle/phi/kernels/gpu/p_send_kernel.cu |
| 258 | pad | paddle/fluid/operators/pad_op.cc | 1 | paddle/phi/kernels/cpu/pad_kernel.cc<br />paddle/phi/kernels/gpu/pad_kernel.cu<br />paddle/phi/kernels/onednn/pad_kernel.cc<br />paddle/phi/kernels/xpu/pad_kernel.cc |
| 259 | pad2d | paddle/fluid/operators/pad2d_op.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 260 | partial_allgather | paddle/fluid/operators/collective/partial_allgather_op.cc<br />paddle/fluid/operators/collective/partial_allgather_op.cu.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 261 | partial_concat | paddle/fluid/operators/partial_concat_op.cc<br />paddle/fluid/operators/partial_concat_op.cu | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 262 | partial_recv | paddle/fluid/operators/collective/partial_recv_op.cc<br />paddle/fluid/operators/collective/partial_recv_op.cu.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 263 | partial_send | paddle/fluid/operators/collective/partial_send_op.cc<br />paddle/fluid/operators/collective/partial_send_op.cu.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 264 | partial_sum | paddle/fluid/operators/partial_sum_op.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 265 | polygon_box_transform | paddle/fluid/operators/detection/polygon_box_transform_op.cc<br />paddle/fluid/operators/detection/polygon_box_transform_op.cu | 2 | test/legacy_test/test_polygon_box_transform.py |
| 266 | positive_negative_pair | paddle/fluid/operators/positive_negative_pair_op.cc | 2 | test/legacy_test/test_positive_negative_pair_op.py |
| 267 | pow2_decay_with_linear_warmup | paddle/fluid/operators/optimizers/pow2_decay_with_linear_warmup_op.cc | 1 | paddle/phi/kernels/cpu/pow2_decay_with_linear_warmup_kernel.cc<br />paddle/phi/kernels/gpu/pow2_decay_with_linear_warmup_kernel.cu<br />paddle/phi/kernels/xpu/pow2_decay_with_linear_warmup_kernel.cc |
| 268 | pow_p | paddle/fluid/operators/prim_ops/pow_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 269 | precision_recall | paddle/fluid/operators/metrics/precision_recall_op.cc | 2 | test/legacy_test/test_precision_recall_op.py |
| 270 | print | paddle/fluid/operators/print_op.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 271 | proximal_gd | paddle/fluid/operators/optimizers/proximal_gd_op.cc<br />paddle/fluid/operators/optimizers/proximal_gd_op.cu | 2 | test/legacy_test/test_proximal_gd_op.py |
| 272 | prune_gate_by_capacity | paddle/fluid/operators/prune_gate_by_capacity_op.cc | 1 | paddle/phi/kernels/cpu/prune_gate_by_capacity_kernel.cc<br />paddle/phi/kernels/gpu/prune_gate_by_capacity_kernel.cu |
| 273 | pull_box_extended_sparse | paddle/fluid/operators/pull_box_extended_sparse_op.cc<br />paddle/fluid/operators/pull_box_extended_sparse_op.cu | 3 | python/paddle/incubate/layers/nn.py |
| 274 | pull_box_sparse | paddle/fluid/operators/pull_box_sparse_op.cc<br />paddle/fluid/operators/pull_box_sparse_op.kps | 3 | python/paddle/incubate/distributed/fleet/parameter_server/ir/trainer_pass.py<br />python/paddle/incubate/layers/nn.py<br />python/paddle/distributed/passes/ps_trainer_pass.py |
| 275 | pull_gpups_sparse | paddle/fluid/operators/pull_gpups_sparse_op.cc<br />paddle/fluid/operators/pull_gpups_sparse_op.cu | 3 | python/paddle/incubate/distributed/fleet/parameter_server/ir/trainer_pass.py<br />python/paddle/incubate/layers/nn.py<br />python/paddle/distributed/passes/ps_trainer_pass.py |
| 276 | pull_sparse | paddle/fluid/operators/pull_sparse_op.cc | 3 | python/paddle/incubate/distributed/fleet/parameter_server/pslib/__init__.py |
| 277 | pull_sparse_v2 | paddle/fluid/operators/pull_sparse_v2_op.cc | 3 | python/paddle/incubate/distributed/fleet/parameter_server/pslib/__init__.py |
| 278 | push_box_extended_sparse | paddle/fluid/operators/pull_box_extended_sparse_op.cc<br />paddle/fluid/operators/pull_box_extended_sparse_op.cu |  |  |
| 279 | push_box_sparse | paddle/fluid/operators/pull_box_sparse_op.cc<br />paddle/fluid/operators/pull_box_sparse_op.kps | 3 | python/paddle/incubate/distributed/fleet/parameter_server/ir/trainer_pass.py |
| 280 | push_dense | paddle/fluid/operators/push_dense_op.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 281 | push_gpups_sparse | paddle/fluid/operators/pull_gpups_sparse_op.cc<br />paddle/fluid/operators/pull_gpups_sparse_op.cu |  |  |
| 282 | push_sparse | paddle/fluid/operators/pull_sparse_op.cc |  |  |
| 283 | push_sparse_v2 | paddle/fluid/operators/pull_sparse_v2_op.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 284 | py_func | paddle/fluid/operators/py_func_op.cc | 3 | python/paddle/static/nn/common.py |
| 285 | pylayer | paddle/fluid/operators/controlflow/pylayer_op.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 286 | pyramid_hash | paddle/fluid/operators/pyramid_hash_op.cc | 3 | python/paddle/incubate/layers/nn.py |
| 287 | quantize | paddle/fluid/operators/mkldnn/quantize_mkldnn_op.cc<br />paddle/fluid/operators/quantize_op.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 288 | quantize_linear | paddle/fluid/operators/quantize_linear_op.cc<br />paddle/fluid/operators/quantize_linear_op.cu | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 289 | random_routing | paddle/fluid/operators/random_routing_op.cc | 1 | paddle/phi/kernels/cpu/random_routing_kernel.cc<br />paddle/phi/kernels/gpu/random_routing_kernel.cu |
| 290 | rank_attention | paddle/fluid/operators/rank_attention_op.cc<br />paddle/fluid/operators/rank_attention_op.cu | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 291 | rank_loss | paddle/fluid/operators/rank_loss_op.cc | 2 | test/legacy_test/test_rank_loss_op.py |
| 292 | read | paddle/fluid/operators/reader/read_op.cc | 3 | python/paddle/static/amp/fp16_utils.py<br />python/paddle/static/amp/bf16/amp_utils.py<br />python/paddle/base/framework.py |
| 293 | read_file | paddle/fluid/operators/read_file_op.cc | 1 | paddle/phi/kernels/cpu/read_file_kernel.cc |
| 294 | read_from_array | paddle/fluid/operators/controlflow/tensor_array_read_write_op.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 295 | recurrent | paddle/fluid/operators/recurrent_op.cc |  |  |
| 296 | recv_v2 | paddle/fluid/operators/collective/recv_v2_op.cc<br />paddle/fluid/operators/collective/recv_v2_op.cu.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 297 | reduce_mean | paddle/fluid/operators/reduce_ops/reduce_mean_op.cc | 3 | python/paddle/tensor/stat.py |
| 298 | reduce_sum_p | paddle/fluid/operators/prim_ops/reduce_sum_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 299 | reorder_lod_tensor_by_rank | paddle/fluid/operators/reorder_lod_tensor_by_rank_op.cc |  |  |
| 300 | repeat_interleave | paddle/fluid/operators/repeat_interleave_op.cc | 1 | paddle/phi/kernels/cpu/repeat_interleave_kernel.cc<br />paddle/phi/kernels/gpu/repeat_interleave_kernel.cu |
| 301 | requantize | paddle/fluid/operators/mkldnn/requantize_mkldnn_op.cc<br />paddle/fluid/operators/requantize_op.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 302 | reshape | paddle/fluid/operators/reshape_op.cc | 1 | paddle/phi/kernels/onednn/reshape_kernel.cc |
| 303 | reshape2 | paddle/fluid/operators/reshape_op.cc | 3 | python/paddle/tensor/manipulation.py<br />python/paddle/base/framework.py<br />python/paddle/base/layer_helper_base.py |
| 304 | reshape_p | paddle/fluid/operators/prim_ops/reshape_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 305 | resnet_basic_block | paddle/fluid/operators/fused/resnet_basic_block_op.cc<br />paddle/fluid/operators/fused/resnet_basic_block_op_xpu.cc | 3 | python/paddle/incubate/xpu/resnet_block.py |
| 306 | resnet_unit | paddle/fluid/operators/fused/resnet_unit_op.cc<br />paddle/fluid/operators/fused/resnet_unit_op.cu<br />paddle/fluid/operators/fused/resnet_unit_op_xpu.cc | 3 | python/paddle/static/amp/fp16_utils.py<br />python/paddle/incubate/operators/resnet_unit.py<br />python/paddle/distributed/passes/auto_parallel_fp16.py |
| 307 | retinanet_detection_output | paddle/fluid/operators/detection/retinanet_detection_output_op.cc | 2 | test/legacy_test/test_retinanet_detection_output.py |
| 308 | retinanet_target_assign | paddle/fluid/operators/detection/rpn_target_assign_op.cc | 2 | test/legacy_test/test_rpn_target_assign_op.py |
| 309 | row_conv | paddle/fluid/operators/row_conv_op.cc<br />paddle/fluid/operators/row_conv_op.cu | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 310 | rpn_target_assign | paddle/fluid/operators/detection/rpn_target_assign_op.cc | 2 | test/legacy_test/test_rpn_target_assign_op.py |
| 311 | rrelu | paddle/fluid/operators/rrelu_op.cc | 1 | paddle/phi/kernels/cpu/rrelu_kernel.cc<br />paddle/phi/kernels/gpu/rrelu_kernel.cu |
| 312 | rsqrt_p | paddle/fluid/operators/prim_ops/rsqrt_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 313 | run_program | paddle/fluid/operators/run_program_op.cc<br />paddle/fluid/operators/run_program_op.cu | 3 | python/paddle/device/cuda/graphs.py |
| 314 | sampling_id | paddle/fluid/operators/sampling_id_op.cc<br />paddle/fluid/operators/sampling_id_op.cu<br />paddle/fluid/operators/sampling_id_op_xpu.cc |  |  |
| 315 | save | paddle/fluid/operators/save_op.cc | 3 | python/paddle/static/io.py<br />python/paddle/static/quantization/post_training_quantization.py<br />python/paddle/incubate/distributed/fleet/utils.py |
| 316 | save_combine | paddle/fluid/operators/save_combine_op.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 317 | save_combine_tensor | paddle/fluid/operators/save_combine_op.cc<br />paddle/fluid/operators/save_combine_op.cu |  |  |
| 318 | save_combine_vocab | paddle/fluid/operators/save_combine_op.cc<br />paddle/fluid/operators/save_combine_op.cu |  |  |
| 319 | save_sr | paddle/fluid/operators/save_op.cc | 2 | test/cpp/fluid/save_load_op_test.cc |
| 320 | scatter_add_p | paddle/fluid/operators/prim_ops/scatter_add_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 321 | seed | paddle/fluid/operators/seed_op.cc<br />paddle/fluid/operators/seed_op.cu | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 322 | select_input | paddle/fluid/operators/select_input_op.cc | 3 | python/paddle/static/nn/control_flow.py |
| 323 | select_output | paddle/fluid/operators/select_output_op.cc | 3 | python/paddle/static/nn/control_flow.py |
| 324 | select_p | paddle/fluid/operators/prim_ops/select_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 325 | send | paddle/fluid/operators/pscore/send_op.cc | 3 | python/paddle/base/compiler.py<br />python/paddle/incubate/distributed/fleet/parameter_server/ir/trainer_pass.py<br />python/paddle/incubate/nn/layer/io.py |
| 326 | send_and_recv | paddle/fluid/operators/pscore/send_and_recv_op.cc | 3 | python/paddle/incubate/distributed/fleet/parameter_server/ir/trainer_pass.py<br />python/paddle/distributed/ps/utils/public.py<br />python/paddle/distributed/passes/ps_trainer_pass.py |
| 327 | send_barrier | paddle/fluid/operators/pscore/send_barrier_op.cc | 3 | python/paddle/incubate/distributed/fleet/parameter_server/ir/trainer_pass.py<br />python/paddle/incubate/nn/layer/io.py<br />python/paddle/distributed/passes/ps_trainer_pass.py |
| 328 | send_v2 | paddle/fluid/operators/collective/send_v2_op.cc<br />paddle/fluid/operators/collective/send_v2_op.cu.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 329 | sequence_concat | paddle/fluid/operators/sequence_ops/sequence_concat_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_concat_op.cu.cc | 3 | python/paddle/static/nn/sequence_lod.py |
| 330 | sequence_conv | paddle/fluid/operators/sequence_ops/sequence_conv_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_conv_op.cu.cc<br />paddle/fluid/operators/sequence_ops/sequence_conv_op_xpu.cc | 3 | python/paddle/static/nn/sequence_lod.py |
| 331 | sequence_enumerate | paddle/fluid/operators/sequence_ops/sequence_enumerate_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_enumerate_op.cu | 3 | python/paddle/static/nn/sequence_lod.py |
| 332 | sequence_erase | paddle/fluid/operators/sequence_ops/sequence_erase_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_erase_op.cu | 3 | python/paddle/nn/functional/loss.py |
| 333 | sequence_expand | paddle/fluid/operators/sequence_ops/sequence_expand_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_expand_op.cu | 3 | python/paddle/static/nn/sequence_lod.py |
| 334 | sequence_expand_as | paddle/fluid/operators/sequence_ops/sequence_expand_as_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_expand_as_op.cu | 3 | python/paddle/static/nn/sequence_lod.py |
| 335 | sequence_mask | paddle/fluid/operators/sequence_ops/sequence_mask_op.cc | 1 | paddle/phi/kernels/cpu/sequence_mask_kernel.cc<br />paddle/phi/kernels/gpu/sequence_mask_kernel.cu |
| 336 | sequence_pad | paddle/fluid/operators/sequence_ops/sequence_pad_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_pad_op.cu | 3 | python/paddle/static/nn/sequence_lod.py |
| 337 | sequence_pool | paddle/fluid/operators/sequence_ops/sequence_pool_op.cc | 1 | paddle/phi/kernels/cpu/sequence_pool_kernel.cc<br />paddle/phi/kernels/gpu/sequence_pool_kernel.cu |
| 338 | sequence_reshape | paddle/fluid/operators/sequence_ops/sequence_reshape_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_reshape_op.cu | 3 | python/paddle/static/nn/sequence_lod.py |
| 339 | sequence_reverse | paddle/fluid/operators/sequence_ops/sequence_reverse_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_reverse_op.cu | 3 | python/paddle/static/nn/sequence_lod.py |
| 340 | sequence_scatter | paddle/fluid/operators/sequence_ops/sequence_scatter_op.cc | 3 | python/paddle/static/nn/sequence_lod.py |
| 341 | sequence_slice | paddle/fluid/operators/sequence_ops/sequence_slice_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_slice_op.cu | 3 | python/paddle/static/nn/sequence_lod.py |
| 342 | sequence_softmax | paddle/fluid/operators/sequence_ops/sequence_softmax_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_softmax_op.cu | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 343 | sequence_unpad | paddle/fluid/operators/sequence_ops/sequence_unpad_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_unpad_op.cu<br />paddle/fluid/operators/sequence_ops/sequence_unpad_op_xpu.cc | 3 | python/paddle/static/nn/sequence_lod.py |
| 344 | set_value | paddle/fluid/operators/set_value_op.cc | 1 | paddle/phi/kernels/cpu/set_value_kernel.cc<br />paddle/phi/kernels/gpu/set_value_kernel.cu<br />paddle/phi/kernels/xpu/set_value_kernel.cc |
| 345 | share_data | paddle/fluid/operators/share_data_op.cc<br />paddle/fluid/operators/share_data_op.cu | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 346 | shrink_rnn_memory | paddle/fluid/operators/shrink_rnn_memory_op.cc |  |  |
| 347 | shuffle_batch | paddle/fluid/operators/shuffle_batch_op.cc | 1 | paddle/phi/kernels/cpu/shuffle_batch_kernel.cc<br />paddle/phi/kernels/gpu/shuffle_batch_kernel.cu |
| 348 | shuffle_channel | paddle/fluid/operators/shuffle_channel_op.cc<br />paddle/fluid/operators/shuffle_channel_op.cu | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 349 | similarity_focus | paddle/fluid/operators/similarity_focus_op.cc | 2 | test/legacy_test/test_similarity_focus_op.py |
| 350 | sin_p | paddle/fluid/operators/prim_ops/sin_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 351 | slice | paddle/fluid/operators/slice_op.cc | 1 | paddle/phi/kernels/cpu/slice_kernel.cc<br />paddle/phi/kernels/gpu/slice_kernel.cu.cc<br />paddle/phi/kernels/onednn/slice_kernel.cc<br />paddle/phi/kernels/xpu/slice_kernel.cc |
| 352 | slice_assign_p | paddle/fluid/operators/prim_ops/slice_assign_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 353 | slice_select_p | paddle/fluid/operators/prim_ops/slice_select_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 354 | soft_relu | paddle/fluid/operators/activation_op.cc<br />paddle/fluid/operators/soft_relu_op.cu | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 355 | sparse_attention | paddle/fluid/operators/sparse_attention_op.cc<br />paddle/fluid/operators/sparse_attention_op.cu | 3 | python/paddle/nn/functional/sparse_attention.py |
| 356 | sparse_indices | paddle/fluid/operators/sparse_manual_op.cc | 3 | python/paddle/base/layers/math_op_patch.py |
| 357 | sparse_momentum | paddle/fluid/operators/optimizers/sparse_momentum_op.cc<br />paddle/fluid/operators/optimizers/sparse_momentum_op.cu | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 358 | split | paddle/fluid/operators/split_op.cc | 1 | paddle/phi/kernels/cpu/split_kernel.cc<br />paddle/phi/kernels/gpu/split_kernel.cu<br />paddle/phi/kernels/onednn/split_kernel.cc<br />paddle/phi/kernels/xpu/split_kernel.cc |
| 359 | split_lod_tensor | paddle/fluid/operators/split_lod_tensor_op.cc |  |  |
| 360 | split_p | paddle/fluid/operators/prim_ops/split_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 361 | spp | paddle/fluid/operators/spp_op.cc<br />paddle/fluid/operators/spp_op.cu.cc | 2 | test/legacy_test/test_spp_op.py |
| 362 | sqrt_p | paddle/fluid/operators/prim_ops/sqrt_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 363 | stft | paddle/fluid/operators/stft_op.cc | 1 | paddle/phi/kernels/cpu/stft_kernel.cc<br />paddle/phi/kernels/gpu/stft_kernel.cu |
| 364 | sub_p | paddle/fluid/operators/prim_ops/sub_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 365 | sum | paddle/fluid/operators/sum_op.cc | 1 | paddle/phi/kernels/reduce_sum_kernel.cc |
| 366 | sync_batch_norm | paddle/fluid/operators/sync_batch_norm_op.cc<br />paddle/fluid/operators/sync_batch_norm_op.cu | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 367 | sync_batch_norm_coo | paddle/fluid/operators/sync_batch_norm_op.cu |  |  |
| 368 | tanh_p | paddle/fluid/operators/prim_ops/tanh_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py<br />python/paddle/incubate/autograd/primreg.py |
| 369 | tdm_child | paddle/fluid/operators/tdm_child_op.cc | 3 | python/paddle/incubate/layers/nn.py |
| 370 | tdm_sampler | paddle/fluid/operators/tdm_sampler_op.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 371 | teacher_student_sigmoid_loss | paddle/fluid/operators/teacher_student_sigmoid_loss_op.cc | 2 | test/legacy_test/test_teacher_student_sigmoid_loss_op.py |
| 372 | temporal_shift | paddle/fluid/operators/temporal_shift_op.cu | 1 | paddle/phi/kernels/cpu/temporal_shift_kernel.cc<br />paddle/phi/kernels/gpu/temporal_shift_kernel.cu<br />paddle/phi/kernels/xpu/temporal_shift_kernel.cc |
| 373 | tensor_array_to_tensor | paddle/fluid/operators/tensor_array_to_tensor_op.cc | 3 | python/paddle/tensor/manipulation.py |
| 374 | tensorrt_engine | paddle/fluid/operators/tensorrt/tensorrt_engine_op.cc | 2 | test/ir/inference/auto_scan_test.py |
| 375 | tile | paddle/fluid/operators/tile_op.cc | 1 | paddle/phi/kernels/cpu/tile_kernel.cc<br />paddle/phi/kernels/gpu/tile_kernel.cu<br />paddle/phi/kernels/xpu/tile_kernel.cc |
| 376 | top_k | paddle/fluid/operators/top_k_op.cc | 2 | test/xpu/test_top_k_op_xpu.py<br />test/legacy_test/test_top_k_op.py<br />test/ir/inference/test_trt_convert_top_k.py |
| 377 | transfer_dtype | paddle/fluid/operators/cast_op.cc | 2 | test/amp/test_amp_master_grad.py<br />test/legacy_test/test_transfer_dtype_op.py |
| 378 | transfer_layout | paddle/fluid/operators/transfer_layout_op.cc | 2 | test/legacy_test/test_trans_layout_op.py<br />test/legacy_test/test_transfer_layout_op.py<br />test/ir/inference/test_transfer_layout_elim_pass.py |
| 379 | transpose | paddle/fluid/operators/transpose_op.cc | 1 | paddle/phi/kernels/cpu/transpose_kernel.cc<br />paddle/phi/kernels/gpu/transpose_kernel.cu<br />paddle/phi/kernels/onednn/transpose_kernel.cc<br />paddle/phi/kernels/xpu/transpose_kernel.cc |
| 380 | transpose2 | paddle/fluid/operators/transpose_op.cc | 3 | python/paddle/tensor/manipulation.py<br />python/paddle/tensor/linalg.py<br />python/paddle/base/framework.py |
| 381 | transpose_p | paddle/fluid/operators/prim_ops/transpose_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 382 | trilinear_interp | paddle/fluid/operators/interpolate_op.cc | 1 | paddle/phi/kernels/cpu/interpolate_kernel.cc<br />paddle/phi/kernels/gpu/interpolate_kernel.cu |
| 383 | uniform_random_batch_size_like | paddle/fluid/operators/uniform_random_batch_size_like_op.cc<br />paddle/fluid/operators/uniform_random_batch_size_like_op.cu | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 384 | uniform_random_inplace | paddle/fluid/operators/uniform_random_inplace_op_xpu.cc | 2 | test/legacy_test/test_uniform_random_inplace_op.py |
| 385 | uniform_random_p | paddle/fluid/operators/prim_ops/uniform_random_p_op.cc | 3 | python/paddle/incubate/autograd/primops.py |
| 386 | unique_with_counts | paddle/fluid/operators/unique_with_counts_op.cc | 2 | test/legacy_test/test_unique_with_counts.py |
| 387 | unzip | paddle/fluid/operators/unzip_op.cc<br />paddle/fluid/operators/unzip_op.cu | 3 | python/paddle/incubate/operators/unzip.py |
| 388 | var_conv_2d | paddle/fluid/operators/var_conv_2d_op.cc | 2 | test/legacy_test/test_var_conv_2d.py |
| 389 | while | paddle/fluid/operators/controlflow/while_op.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 390 | write_to_array | paddle/fluid/operators/controlflow/tensor_array_read_write_op.cc | 3 | paddle/phi/api/yaml/op_compat.yaml |
| 391 | yolo_box_head | paddle/fluid/operators/fused/yolo_box_head_op.cc<br />paddle/fluid/operators/fused/yolo_box_head_op.cu | 2 | test/ir/inference/test_trt_convert_yolo_box_head.py<br />test/ir/test_ir_yolo_box_pass.py |
| 392 | yolo_box_post | paddle/fluid/operators/fused/yolo_box_post_op.cc<br />paddle/fluid/operators/fused/yolo_box_post_op.cu | 2 | test/ir/inference/test_yolo_box_post.py<br />test/ir/test_ir_yolo_box_pass.py |

