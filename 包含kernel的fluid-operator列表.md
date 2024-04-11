| | op | file |
| - | - | - |
| 1 | add_position_encoding | paddle/fluid/operators/add_position_encoding_op.cc |
| 2 | affine_channel | paddle/fluid/operators/affine_channel_op.cc<br />paddle/fluid/operators/affine_channel_op.cu<br />paddle/fluid/operators/affine_channel_op_xpu.cc |
| 3 | alltoall | paddle/fluid/operators/collective/alltoall_op.cc<br />paddle/fluid/operators/collective/alltoall_op.cu.cc |
| 4 | attention_lstm | paddle/fluid/operators/attention_lstm_op.cc |
| 5 | barrier | paddle/fluid/operators/collective/barrier_op.cc<br />paddle/fluid/operators/collective/barrier_op.cu.cc |
| 6 | batch_fc | paddle/fluid/operators/batch_fc_op.cc<br />paddle/fluid/operators/batch_fc_op.cu |
| 7 | beam_search | paddle/fluid/operators/beam_search_op.cc<br />paddle/fluid/operators/beam_search_op.cu.cc<br />paddle/fluid/operators/beam_search_op_xpu.cc |
| 8 | beam_search_decode | paddle/fluid/operators/beam_search_decode_op.cc<br />paddle/fluid/operators/beam_search_decode_op.cu.cc<br />paddle/fluid/operators/beam_search_decode_op_xpu.cc |
| 9 | bicubic_interp | paddle/fluid/operators/interpolate_op.cc |
| 10 | bilateral_slice | paddle/fluid/operators/bilateral_slice_op.cc<br />paddle/fluid/operators/bilateral_slice_op.cu |
| 11 | bilinear_interp | paddle/fluid/operators/interpolate_op.cc |
| 12 | bipartite_match | paddle/fluid/operators/detection/bipartite_match_op.cc |
| 13 | box_clip | paddle/fluid/operators/detection/box_clip_op.cc<br />paddle/fluid/operators/detection/box_clip_op.cu |
| 14 | box_decoder_and_assign | paddle/fluid/operators/detection/box_decoder_and_assign_op.cc<br />paddle/fluid/operators/detection/box_decoder_and_assign_op.cu |
| 15 | bpr_loss | paddle/fluid/operators/bpr_loss_op.cc |
| 16 | c_allgather | paddle/fluid/operators/collective/c_allgather_op.cc<br />paddle/fluid/operators/collective/c_allgather_op.cu.cc<br />paddle/fluid/operators/collective/c_allgather_op_xpu.cc |
| 17 | c_allreduce_avg | paddle/fluid/operators/collective/c_allreduce_avg_op.cu.cc |
| 18 | c_allreduce_max | paddle/fluid/operators/collective/c_allreduce_max_op.cc<br />paddle/fluid/operators/collective/c_allreduce_max_op.cu.cc<br />paddle/fluid/operators/collective/c_allreduce_max_op_xpu.cc |
| 19 | c_allreduce_min | paddle/fluid/operators/collective/c_allreduce_min_op.cc<br />paddle/fluid/operators/collective/c_allreduce_min_op.cu.cc<br />paddle/fluid/operators/collective/c_allreduce_min_op_xpu.cc |
| 20 | c_allreduce_prod | paddle/fluid/operators/collective/c_allreduce_prod_op.cc<br />paddle/fluid/operators/collective/c_allreduce_prod_op.cu.cc<br />paddle/fluid/operators/collective/c_allreduce_prod_op_xpu.cc |
| 21 | c_allreduce_sum | paddle/fluid/operators/collective/c_allreduce_sum_op.cc<br />paddle/fluid/operators/collective/c_allreduce_sum_op.cu.cc<br />paddle/fluid/operators/collective/c_allreduce_sum_op_xpu.cc |
| 22 | c_broadcast | paddle/fluid/operators/collective/c_broadcast_op.cc<br />paddle/fluid/operators/collective/c_broadcast_op.cu.cc<br />paddle/fluid/operators/collective/c_broadcast_op_xpu.cc |
| 23 | c_comm_init_all | paddle/fluid/operators/collective/c_comm_init_all_op.cu.cc<br />paddle/fluid/operators/collective/c_comm_init_all_op_xpu.cc |
| 24 | c_concat | paddle/fluid/operators/collective/c_concat_op.cc<br />paddle/fluid/operators/collective/c_concat_op.cu.cc<br />paddle/fluid/operators/collective/c_concat_op_xpu.cc |
| 25 | c_reduce_avg | paddle/fluid/operators/collective/c_reduce_avg_op.cu.cc |
| 26 | c_reduce_max | paddle/fluid/operators/collective/c_reduce_max_op.cc<br />paddle/fluid/operators/collective/c_reduce_max_op.cu.cc<br />paddle/fluid/operators/collective/c_reduce_max_op_xpu.cc |
| 27 | c_reduce_min | paddle/fluid/operators/collective/c_reduce_min_op.cc<br />paddle/fluid/operators/collective/c_reduce_min_op.cu.cc<br />paddle/fluid/operators/collective/c_reduce_min_op_xpu.cc |
| 28 | c_reduce_prod | paddle/fluid/operators/collective/c_reduce_prod_op.cc<br />paddle/fluid/operators/collective/c_reduce_prod_op.cu.cc<br />paddle/fluid/operators/collective/c_reduce_prod_op_xpu.cc |
| 29 | c_reduce_sum | paddle/fluid/operators/collective/c_reduce_sum_op.cc<br />paddle/fluid/operators/collective/c_reduce_sum_op.cu.cc<br />paddle/fluid/operators/collective/c_reduce_sum_op_xpu.cc |
| 30 | c_reducescatter | paddle/fluid/operators/collective/c_reducescatter_op.cc<br />paddle/fluid/operators/collective/c_reducescatter_op.cu.cc |
| 31 | c_scatter | paddle/fluid/operators/collective/c_scatter_op.cc<br />paddle/fluid/operators/collective/c_scatter_op.cu.cc |
| 32 | c_softmax_with_cross_entropy | paddle/fluid/operators/collective/c_softmax_with_cross_entropy_op.cc<br />paddle/fluid/operators/collective/c_softmax_with_cross_entropy_op.cu<br />paddle/fluid/operators/collective/c_softmax_with_cross_entropy_op_xpu.cc |
| 33 | c_sync_calc_stream | paddle/fluid/operators/collective/c_sync_calc_stream_op.cu.cc<br />paddle/fluid/operators/collective/c_sync_calc_stream_op_xpu.cc |
| 34 | c_sync_comm_stream | paddle/fluid/operators/collective/c_sync_comm_stream_op.cu.cc<br />paddle/fluid/operators/collective/c_sync_comm_stream_op_xpu.cc |
| 35 | chunk_eval | paddle/fluid/operators/chunk_eval_op.cc |
| 36 | cinn_instruction_run | paddle/fluid/operators/cinn/cinn_instruction_run_op.cc<br />paddle/fluid/operators/cinn/cinn_instruction_run_op.cu.cc |
| 37 | cinn_launch | paddle/fluid/operators/cinn/cinn_launch_op.cc<br />paddle/fluid/operators/cinn/cinn_launch_op.cu.cc |
| 38 | class_center_sample | paddle/fluid/operators/class_center_sample_op.cu |
| 39 | collect_fpn_proposals | paddle/fluid/operators/detection/collect_fpn_proposals_op.cc<br />paddle/fluid/operators/detection/collect_fpn_proposals_op.cu |
| 40 | conv2d_inception_fusion | paddle/fluid/operators/fused/fusion_conv_inception_op.cu |
| 41 | correlation | paddle/fluid/operators/correlation_op.cc<br />paddle/fluid/operators/correlation_op.cu |
| 42 | crf_decoding | paddle/fluid/operators/crf_decoding_op.cc |
| 43 | crop | paddle/fluid/operators/crop_op.cc |
| 44 | cross_entropy | paddle/fluid/operators/cross_entropy_op.cc<br />paddle/fluid/operators/cross_entropy_op.cu |
| 45 | cross_entropy2 | paddle/fluid/operators/cross_entropy_op.cc<br />paddle/fluid/operators/cross_entropy_op.cu |
| 46 | cross_entropy_grad2 | paddle/fluid/operators/cross_entropy_op.cc<br />paddle/fluid/operators/cross_entropy_op.cu |
| 47 | ctc_align | paddle/fluid/operators/ctc_align_op.cc<br />paddle/fluid/operators/ctc_align_op.cu |
| 48 | cvm | paddle/fluid/operators/cvm_op.cc<br />paddle/fluid/operators/cvm_op.cu |
| 49 | data_norm | paddle/fluid/operators/data_norm_op.cc<br />paddle/fluid/operators/data_norm_op.cu |
| 50 | deformable_psroi_pooling | paddle/fluid/operators/deformable_psroi_pooling_op.cc<br />paddle/fluid/operators/deformable_psroi_pooling_op.cu |
| 51 | density_prior_box | paddle/fluid/operators/detection/density_prior_box_op.cc<br />paddle/fluid/operators/detection/density_prior_box_op.cu |
| 52 | dequantize_abs_max | paddle/fluid/operators/dequantize_abs_max_op.cc<br />paddle/fluid/operators/dequantize_abs_max_op.cu |
| 53 | dequantize_log | paddle/fluid/operators/dequantize_log_op.cc<br />paddle/fluid/operators/dequantize_log_op.cu |
| 54 | detection_map | paddle/fluid/operators/detection_map_op.cc |
| 55 | dgc_clip_by_norm | paddle/fluid/operators/dgc_clip_by_norm_op.cc<br />paddle/fluid/operators/dgc_clip_by_norm_op.cu |
| 56 | distributed_fused_lamb | paddle/fluid/operators/optimizers/distributed_fused_lamb_op.cc<br />paddle/fluid/operators/optimizers/distributed_fused_lamb_op.cu |
| 57 | distributed_lookup_table | paddle/fluid/operators/pscore/distributed_lookup_table_op.cc<br />paddle/fluid/operators/pscore/distributed_lookup_table_op.cu.cc |
| 58 | distributed_push_sparse | paddle/fluid/operators/pscore/distributed_push_sparse_op.cc<br />paddle/fluid/operators/pscore/distributed_push_sparse_op.cu.cc |
| 59 | dpsgd | paddle/fluid/operators/optimizers/dpsgd_op.cc |
| 60 | expand | paddle/fluid/operators/expand_op.cc |
| 61 | fake_channel_wise_dequantize_max_abs | paddle/fluid/operators/fake_dequantize_op.cc<br />paddle/fluid/operators/fake_dequantize_op.cu |
| 62 | fake_channel_wise_quantize_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |
| 63 | fake_channel_wise_quantize_dequantize_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |
| 64 | fake_dequantize_max_abs | paddle/fluid/operators/fake_dequantize_op.cc<br />paddle/fluid/operators/fake_dequantize_op.cu |
| 65 | fake_quantize_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |
| 66 | fake_quantize_dequantize_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |
| 67 | fake_quantize_dequantize_moving_average_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |
| 68 | fake_quantize_moving_average_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |
| 69 | fake_quantize_range_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |
| 70 | faster_tokenizer | paddle/fluid/operators/string/faster_tokenizer_op.cc |
| 71 | fetch_v2 | paddle/fluid/operators/controlflow/fetch_v2_op.cc |
| 72 | fill_zeros_like | paddle/fluid/operators/fill_zeros_like_op.cc<br />paddle/fluid/operators/fill_zeros_like_op.cu.cc |
| 73 | fill_zeros_like2 | paddle/fluid/operators/fill_zeros_like_op.cc<br />paddle/fluid/operators/fill_zeros_like_op.cu.cc |
| 74 | flatten2 | paddle/fluid/operators/flatten_op.cc |
| 75 | fsp | paddle/fluid/operators/fsp_op.cc<br />paddle/fluid/operators/fsp_op.cu |
| 76 | ftrl | paddle/fluid/operators/optimizers/ftrl_op.cc<br />paddle/fluid/operators/optimizers/ftrl_op.cu |
| 77 | fused_attention | paddle/fluid/operators/fused/fused_attention_op.cu |
| 78 | fused_elemwise_activation | paddle/fluid/operators/fused/fused_elemwise_activation_op.cc<br />paddle/fluid/operators/fused/fused_elemwise_activation_op.cu |
| 79 | fused_elemwise_add_activation | paddle/fluid/operators/fused/fused_elemwise_activation_op.cc<br />paddle/fluid/operators/fused/fused_elemwise_activation_op.cu |
| 80 | fused_embedding_fc_lstm | paddle/fluid/operators/fused/fused_embedding_fc_lstm_op.cc |
| 81 | fused_embedding_seq_pool | paddle/fluid/operators/fused/fused_embedding_seq_pool_op.cc |
| 82 | fused_feedforward | paddle/fluid/operators/fused/fused_feedforward_op.cu |
| 83 | fused_gate_attention | paddle/fluid/operators/fused/fused_gate_attention_op.cu |
| 84 | fused_multi_transformer | paddle/fluid/operators/fused/fused_multi_transformer_op.cu |
| 85 | fused_multi_transformer_int8 | paddle/fluid/operators/fused/fused_multi_transformer_int8_op.cu |
| 86 | fused_seqpool_cvm | paddle/fluid/operators/fused/fused_seqpool_cvm_op.cc<br />paddle/fluid/operators/fused/fused_seqpool_cvm_op.cu |
| 87 | fused_token_prune | paddle/fluid/operators/fused_token_prune_op.cu |
| 88 | fusion_lstm | paddle/fluid/operators/fused/fusion_lstm_op.cc |
| 89 | fusion_seqpool_concat | paddle/fluid/operators/fused/fusion_seqpool_concat_op.cc |
| 90 | fusion_seqpool_cvm_concat | paddle/fluid/operators/fused/fusion_seqpool_cvm_concat_op.cc |
| 91 | generate_mask_labels | paddle/fluid/operators/detection/generate_mask_labels_op.cc |
| 92 | generate_proposal_labels | paddle/fluid/operators/detection/generate_proposal_labels_op.cc |
| 93 | generate_proposals | paddle/fluid/operators/detection/generate_proposals_op.cc |
| 94 | get_tensor_from_selected_rows | paddle/fluid/operators/get_tensor_from_selected_rows_op.cc |
| 95 | global_gather | paddle/fluid/operators/collective/global_gather_op.cc<br />paddle/fluid/operators/collective/global_gather_op.cu.cc |
| 96 | global_scatter | paddle/fluid/operators/collective/global_scatter_op.cc<br />paddle/fluid/operators/collective/global_scatter_op.cu.cc |
| 97 | gru | paddle/fluid/operators/gru_op.cc<br />paddle/fluid/operators/gru_op.cu.cc |
| 98 | gru_unit | paddle/fluid/operators/gru_unit_op.cc<br />paddle/fluid/operators/gru_unit_op.cu |
| 99 | hash | paddle/fluid/operators/hash_op.cc |
| 100 | hinge_loss | paddle/fluid/operators/hinge_loss_op.cc |
| 101 | im2sequence | paddle/fluid/operators/im2sequence_op.cc |
| 102 | iou_similarity | paddle/fluid/operators/detection/iou_similarity_op.cc<br />paddle/fluid/operators/detection/iou_similarity_op.cu<br />paddle/fluid/operators/detection/iou_similarity_op_xpu.cc |
| 103 | isinf | paddle/fluid/operators/isfinite_op.cc |
| 104 | isnan | paddle/fluid/operators/isfinite_op.cc |
| 105 | l1_norm | paddle/fluid/operators/l1_norm_op.cc |
| 106 | linear_chain_crf | paddle/fluid/operators/linear_chain_crf_op.cc |
| 107 | linear_interp | paddle/fluid/operators/interpolate_op.cc |
| 108 | load | paddle/fluid/operators/load_op.cc |
| 109 | load_combine | paddle/fluid/operators/load_combine_op.cc<br />paddle/fluid/operators/load_combine_op.cu<br />paddle/fluid/operators/load_combine_op_xpu.cc |
| 110 | load_sr | paddle/fluid/operators/load_op.cc |
| 111 | locality_aware_nms | paddle/fluid/operators/detection/locality_aware_nms_op.cc |
| 112 | lod_reset | paddle/fluid/operators/lod_reset_op.cc<br />paddle/fluid/operators/lod_reset_op.cu |
| 113 | log_loss | paddle/fluid/operators/log_loss_op_xpu.cc |
| 114 | logical_and | paddle/fluid/operators/controlflow/logicaland_op_xpu.cc |
| 115 | logical_or | paddle/fluid/operators/controlflow/logicalor_op_xpu.cc |
| 116 | logicalnot | paddle/fluid/operators/controlflow/logicalnot_op_xpu.cc |
| 117 | lookup_table | paddle/fluid/operators/lookup_table_op.cc |
| 118 | lookup_table_dequant | paddle/fluid/operators/lookup_table_dequant_op.cc |
| 119 | lrn | paddle/fluid/operators/lrn_op.cc<br />paddle/fluid/operators/lrn_op.cu |
| 120 | lstm | paddle/fluid/operators/lstm_op.cc<br />paddle/fluid/operators/lstm_op.cu.cc |
| 121 | margin_cross_entropy | paddle/fluid/operators/margin_cross_entropy_op.cu |
| 122 | match_matrix_tensor | paddle/fluid/operators/match_matrix_tensor_op.cc |
| 123 | mine_hard_examples | paddle/fluid/operators/detection/mine_hard_examples_op.cc |
| 124 | minus | paddle/fluid/operators/minus_op.cc |
| 125 | modified_huber_loss | paddle/fluid/operators/modified_huber_loss_op.cc<br />paddle/fluid/operators/modified_huber_loss_op.cu |
| 126 | moving_average_abs_max_scale | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |
| 127 | mp_allreduce_sum | paddle/fluid/operators/collective/mp_allreduce_sum_op.cc<br />paddle/fluid/operators/collective/mp_allreduce_sum_op.cu.cc<br />paddle/fluid/operators/collective/mp_allreduce_sum_op_xpu.cc |
| 128 | multiclass_nms | paddle/fluid/operators/detection/multiclass_nms_op.cc |
| 129 | multiclass_nms2 | paddle/fluid/operators/detection/multiclass_nms_op.cc |
| 130 | ncclAllReduce | paddle/fluid/operators/nccl/nccl_op.cu.cc |
| 131 | ncclBcast | paddle/fluid/operators/nccl/nccl_op.cu.cc |
| 132 | ncclReduce | paddle/fluid/operators/nccl/nccl_op.cu.cc |
| 133 | nce | paddle/fluid/operators/nce_op.cc |
| 134 | nearest_interp | paddle/fluid/operators/interpolate_op.cc |
| 135 | partial_allgather | paddle/fluid/operators/collective/partial_allgather_op.cc<br />paddle/fluid/operators/collective/partial_allgather_op.cu.cc |
| 136 | partial_concat | paddle/fluid/operators/partial_concat_op.cc<br />paddle/fluid/operators/partial_concat_op.cu |
| 137 | partial_recv | paddle/fluid/operators/collective/partial_recv_op.cc<br />paddle/fluid/operators/collective/partial_recv_op.cu.cc |
| 138 | partial_send | paddle/fluid/operators/collective/partial_send_op.cc<br />paddle/fluid/operators/collective/partial_send_op.cu.cc |
| 139 | partial_sum | paddle/fluid/operators/partial_sum_op.cc |
| 140 | polygon_box_transform | paddle/fluid/operators/detection/polygon_box_transform_op.cc<br />paddle/fluid/operators/detection/polygon_box_transform_op.cu |
| 141 | positive_negative_pair | paddle/fluid/operators/positive_negative_pair_op.cc |
| 142 | precision_recall | paddle/fluid/operators/metrics/precision_recall_op.cc |
| 143 | proximal_gd | paddle/fluid/operators/optimizers/proximal_gd_op.cc<br />paddle/fluid/operators/optimizers/proximal_gd_op.cu |
| 144 | pull_box_extended_sparse | paddle/fluid/operators/pull_box_extended_sparse_op.cc<br />paddle/fluid/operators/pull_box_extended_sparse_op.cu |
| 145 | pull_box_sparse | paddle/fluid/operators/pull_box_sparse_op.cc<br />paddle/fluid/operators/pull_box_sparse_op.kps |
| 146 | pull_gpups_sparse | paddle/fluid/operators/pull_gpups_sparse_op.cc<br />paddle/fluid/operators/pull_gpups_sparse_op.cu |
| 147 | pull_sparse | paddle/fluid/operators/pull_sparse_op.cc |
| 148 | pull_sparse_v2 | paddle/fluid/operators/pull_sparse_v2_op.cc |
| 149 | push_box_extended_sparse | paddle/fluid/operators/pull_box_extended_sparse_op.cc<br />paddle/fluid/operators/pull_box_extended_sparse_op.cu |
| 150 | push_box_sparse | paddle/fluid/operators/pull_box_sparse_op.cc<br />paddle/fluid/operators/pull_box_sparse_op.kps |
| 151 | push_dense | paddle/fluid/operators/push_dense_op.cc |
| 152 | push_gpups_sparse | paddle/fluid/operators/pull_gpups_sparse_op.cc<br />paddle/fluid/operators/pull_gpups_sparse_op.cu |
| 153 | push_sparse | paddle/fluid/operators/pull_sparse_op.cc |
| 154 | push_sparse_v2 | paddle/fluid/operators/pull_sparse_v2_op.cc |
| 155 | pyramid_hash | paddle/fluid/operators/pyramid_hash_op.cc |
| 156 | quantize_linear | paddle/fluid/operators/quantize_linear_op.cc<br />paddle/fluid/operators/quantize_linear_op.cu |
| 157 | rank_attention | paddle/fluid/operators/rank_attention_op.cc<br />paddle/fluid/operators/rank_attention_op.cu |
| 158 | rank_loss | paddle/fluid/operators/rank_loss_op.cc |
| 159 | recv_v2 | paddle/fluid/operators/collective/recv_v2_op.cc<br />paddle/fluid/operators/collective/recv_v2_op.cu.cc |
| 160 | resnet_basic_block | paddle/fluid/operators/fused/resnet_basic_block_op_xpu.cc |
| 161 | resnet_unit | paddle/fluid/operators/fused/resnet_unit_op.cu<br />paddle/fluid/operators/fused/resnet_unit_op_xpu.cc |
| 162 | retinanet_detection_output | paddle/fluid/operators/detection/retinanet_detection_output_op.cc |
| 163 | retinanet_target_assign | paddle/fluid/operators/detection/rpn_target_assign_op.cc |
| 164 | row_conv | paddle/fluid/operators/row_conv_op.cc<br />paddle/fluid/operators/row_conv_op.cu |
| 165 | rpn_target_assign | paddle/fluid/operators/detection/rpn_target_assign_op.cc |
| 166 | run_program | paddle/fluid/operators/run_program_op.cc<br />paddle/fluid/operators/run_program_op.cu |
| 167 | sampling_id | paddle/fluid/operators/sampling_id_op.cc<br />paddle/fluid/operators/sampling_id_op.cu<br />paddle/fluid/operators/sampling_id_op_xpu.cc |
| 168 | save | paddle/fluid/operators/save_op.cc |
| 169 | save_combine_tensor | paddle/fluid/operators/save_combine_op.cc<br />paddle/fluid/operators/save_combine_op.cu |
| 170 | save_combine_vocab | paddle/fluid/operators/save_combine_op.cc<br />paddle/fluid/operators/save_combine_op.cu |
| 171 | save_sr | paddle/fluid/operators/save_op.cc |
| 172 | seed | paddle/fluid/operators/seed_op.cc<br />paddle/fluid/operators/seed_op.cu |
| 173 | send_and_recv | paddle/fluid/operators/pscore/send_and_recv_op.cc |
| 174 | send_v2 | paddle/fluid/operators/collective/send_v2_op.cc<br />paddle/fluid/operators/collective/send_v2_op.cu.cc |
| 175 | sequence_concat | paddle/fluid/operators/sequence_ops/sequence_concat_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_concat_op.cu.cc |
| 176 | sequence_conv | paddle/fluid/operators/sequence_ops/sequence_conv_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_conv_op.cu.cc<br />paddle/fluid/operators/sequence_ops/sequence_conv_op_xpu.cc |
| 177 | sequence_enumerate | paddle/fluid/operators/sequence_ops/sequence_enumerate_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_enumerate_op.cu |
| 178 | sequence_erase | paddle/fluid/operators/sequence_ops/sequence_erase_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_erase_op.cu |
| 179 | sequence_expand | paddle/fluid/operators/sequence_ops/sequence_expand_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_expand_op.cu |
| 180 | sequence_expand_as | paddle/fluid/operators/sequence_ops/sequence_expand_as_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_expand_as_op.cu |
| 181 | sequence_pad | paddle/fluid/operators/sequence_ops/sequence_pad_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_pad_op.cu |
| 182 | sequence_reshape | paddle/fluid/operators/sequence_ops/sequence_reshape_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_reshape_op.cu |
| 183 | sequence_reverse | paddle/fluid/operators/sequence_ops/sequence_reverse_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_reverse_op.cu |
| 184 | sequence_scatter | paddle/fluid/operators/sequence_ops/sequence_scatter_op.cc |
| 185 | sequence_slice | paddle/fluid/operators/sequence_ops/sequence_slice_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_slice_op.cu |
| 186 | sequence_softmax | paddle/fluid/operators/sequence_ops/sequence_softmax_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_softmax_op.cu |
| 187 | sequence_unpad | paddle/fluid/operators/sequence_ops/sequence_unpad_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_unpad_op.cu<br />paddle/fluid/operators/sequence_ops/sequence_unpad_op_xpu.cc |
| 188 | share_data | paddle/fluid/operators/share_data_op.cc<br />paddle/fluid/operators/share_data_op.cu |
| 189 | shuffle_channel | paddle/fluid/operators/shuffle_channel_op.cc<br />paddle/fluid/operators/shuffle_channel_op.cu |
| 190 | similarity_focus | paddle/fluid/operators/similarity_focus_op.cc |
| 191 | soft_relu | paddle/fluid/operators/activation_op.cc<br />paddle/fluid/operators/soft_relu_op.cu |
| 192 | sparse_attention | paddle/fluid/operators/sparse_attention_op.cu |
| 193 | sparse_momentum | paddle/fluid/operators/optimizers/sparse_momentum_op.cc<br />paddle/fluid/operators/optimizers/sparse_momentum_op.cu |
| 194 | spp | paddle/fluid/operators/spp_op.cc<br />paddle/fluid/operators/spp_op.cu.cc |
| 195 | sync_batch_norm | paddle/fluid/operators/sync_batch_norm_op.cu |
| 196 | sync_batch_norm_coo | paddle/fluid/operators/sync_batch_norm_op.cu |
| 197 | tdm_child | paddle/fluid/operators/tdm_child_op.cc |
| 198 | tdm_sampler | paddle/fluid/operators/tdm_sampler_op.cc |
| 199 | teacher_student_sigmoid_loss | paddle/fluid/operators/teacher_student_sigmoid_loss_op.cc |
| 200 | temporal_shift | paddle/fluid/operators/temporal_shift_op.cu |
| 201 | top_k | paddle/fluid/operators/top_k_op.cc |
| 202 | trilinear_interp | paddle/fluid/operators/interpolate_op.cc |
| 203 | uniform_random_batch_size_like | paddle/fluid/operators/uniform_random_batch_size_like_op.cc<br />paddle/fluid/operators/uniform_random_batch_size_like_op.cu |
| 204 | uniform_random_inplace | paddle/fluid/operators/uniform_random_inplace_op_xpu.cc |
| 205 | unique_with_counts | paddle/fluid/operators/unique_with_counts_op.cc |
| 206 | unzip | paddle/fluid/operators/unzip_op.cc<br />paddle/fluid/operators/unzip_op.cu |
| 207 | var_conv_2d | paddle/fluid/operators/var_conv_2d_op.cc |
| 208 | yolo_box_head | paddle/fluid/operators/fused/yolo_box_head_op.cu |
| 209 | yolo_box_post | paddle/fluid/operators/fused/yolo_box_post_op.cu |
