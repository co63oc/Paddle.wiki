| | op | file |
| - | - | - |
| 1 | add_position_encoding | paddle/fluid/operators/add_position_encoding_op.cc |
| 2 | add_position_encoding_grad | paddle/fluid/operators/add_position_encoding_op.cc |
| 3 | affine_channel | paddle/fluid/operators/affine_channel_op.cc<br />paddle/fluid/operators/affine_channel_op.cu<br />paddle/fluid/operators/affine_channel_op_xpu.cc |
| 4 | affine_channel_grad | paddle/fluid/operators/affine_channel_op.cc<br />paddle/fluid/operators/affine_channel_op.cu<br />paddle/fluid/operators/affine_channel_op_xpu.cc |
| 5 | alltoall | paddle/fluid/operators/collective/alltoall_op.cc<br />paddle/fluid/operators/collective/alltoall_op.cu.cc |
| 6 | attention_lstm | paddle/fluid/operators/attention_lstm_op.cc |
| 7 | barrier | paddle/fluid/operators/collective/barrier_op.cc<br />paddle/fluid/operators/collective/barrier_op.cu.cc |
| 8 | batch_fc | paddle/fluid/operators/batch_fc_op.cc<br />paddle/fluid/operators/batch_fc_op.cu |
| 9 | batch_fc_grad | paddle/fluid/operators/batch_fc_op.cu |
| 10 | beam_search | paddle/fluid/operators/beam_search_op.cc<br />paddle/fluid/operators/beam_search_op.cu.cc<br />paddle/fluid/operators/beam_search_op_xpu.cc |
| 11 | beam_search_decode | paddle/fluid/operators/beam_search_decode_op.cc<br />paddle/fluid/operators/beam_search_decode_op.cu.cc<br />paddle/fluid/operators/beam_search_decode_op_xpu.cc |
| 12 | bicubic_interp | paddle/fluid/operators/interpolate_op.cc |
| 13 | bicubic_interp_grad | paddle/fluid/operators/interpolate_op.cc |
| 14 | bilateral_slice | paddle/fluid/operators/bilateral_slice_op.cc<br />paddle/fluid/operators/bilateral_slice_op.cu |
| 15 | bilateral_slice_grad | paddle/fluid/operators/bilateral_slice_op.cu |
| 16 | bilinear_interp | paddle/fluid/operators/interpolate_op.cc |
| 17 | bilinear_interp_grad | paddle/fluid/operators/interpolate_op.cc |
| 18 | bipartite_match | paddle/fluid/operators/detection/bipartite_match_op.cc |
| 19 | box_clip | paddle/fluid/operators/detection/box_clip_op.cc<br />paddle/fluid/operators/detection/box_clip_op.cu |
| 20 | box_decoder_and_assign | paddle/fluid/operators/detection/box_decoder_and_assign_op.cc<br />paddle/fluid/operators/detection/box_decoder_and_assign_op.cu |
| 21 | bpr_loss | paddle/fluid/operators/bpr_loss_op.cc |
| 22 | bpr_loss_grad | paddle/fluid/operators/bpr_loss_op.cc |
| 23 | c_allgather | paddle/fluid/operators/collective/c_allgather_op.cc<br />paddle/fluid/operators/collective/c_allgather_op.cu.cc<br />paddle/fluid/operators/collective/c_allgather_op_xpu.cc |
| 24 | c_allreduce_avg | paddle/fluid/operators/collective/c_allreduce_avg_op.cu.cc |
| 25 | c_allreduce_max | paddle/fluid/operators/collective/c_allreduce_max_op.cc<br />paddle/fluid/operators/collective/c_allreduce_max_op.cu.cc<br />paddle/fluid/operators/collective/c_allreduce_max_op_xpu.cc |
| 26 | c_allreduce_min | paddle/fluid/operators/collective/c_allreduce_min_op.cc<br />paddle/fluid/operators/collective/c_allreduce_min_op.cu.cc<br />paddle/fluid/operators/collective/c_allreduce_min_op_xpu.cc |
| 27 | c_allreduce_prod | paddle/fluid/operators/collective/c_allreduce_prod_op.cc<br />paddle/fluid/operators/collective/c_allreduce_prod_op.cu.cc<br />paddle/fluid/operators/collective/c_allreduce_prod_op_xpu.cc |
| 28 | c_allreduce_sum | paddle/fluid/operators/collective/c_allreduce_sum_op.cc<br />paddle/fluid/operators/collective/c_allreduce_sum_op.cu.cc<br />paddle/fluid/operators/collective/c_allreduce_sum_op_xpu.cc |
| 29 | c_broadcast | paddle/fluid/operators/collective/c_broadcast_op.cc<br />paddle/fluid/operators/collective/c_broadcast_op.cu.cc<br />paddle/fluid/operators/collective/c_broadcast_op_xpu.cc |
| 30 | c_comm_init_all | paddle/fluid/operators/collective/c_comm_init_all_op.cu.cc<br />paddle/fluid/operators/collective/c_comm_init_all_op_xpu.cc |
| 31 | c_concat | paddle/fluid/operators/collective/c_concat_op.cc<br />paddle/fluid/operators/collective/c_concat_op.cu.cc<br />paddle/fluid/operators/collective/c_concat_op_xpu.cc |
| 32 | c_reduce_avg | paddle/fluid/operators/collective/c_reduce_avg_op.cu.cc |
| 33 | c_reduce_max | paddle/fluid/operators/collective/c_reduce_max_op.cc<br />paddle/fluid/operators/collective/c_reduce_max_op.cu.cc<br />paddle/fluid/operators/collective/c_reduce_max_op_xpu.cc |
| 34 | c_reduce_min | paddle/fluid/operators/collective/c_reduce_min_op.cc<br />paddle/fluid/operators/collective/c_reduce_min_op.cu.cc<br />paddle/fluid/operators/collective/c_reduce_min_op_xpu.cc |
| 35 | c_reduce_prod | paddle/fluid/operators/collective/c_reduce_prod_op.cc<br />paddle/fluid/operators/collective/c_reduce_prod_op.cu.cc<br />paddle/fluid/operators/collective/c_reduce_prod_op_xpu.cc |
| 36 | c_reduce_sum | paddle/fluid/operators/collective/c_reduce_sum_op.cc<br />paddle/fluid/operators/collective/c_reduce_sum_op.cu.cc<br />paddle/fluid/operators/collective/c_reduce_sum_op_xpu.cc |
| 37 | c_reducescatter | paddle/fluid/operators/collective/c_reducescatter_op.cc<br />paddle/fluid/operators/collective/c_reducescatter_op.cu.cc |
| 38 | c_scatter | paddle/fluid/operators/collective/c_scatter_op.cc<br />paddle/fluid/operators/collective/c_scatter_op.cu.cc |
| 39 | c_softmax_with_cross_entropy | paddle/fluid/operators/collective/c_softmax_with_cross_entropy_op.cc<br />paddle/fluid/operators/collective/c_softmax_with_cross_entropy_op.cu<br />paddle/fluid/operators/collective/c_softmax_with_cross_entropy_op_xpu.cc |
| 40 | c_softmax_with_cross_entropy_grad | paddle/fluid/operators/collective/c_softmax_with_cross_entropy_op.cu<br />paddle/fluid/operators/collective/c_softmax_with_cross_entropy_op_xpu.cc |
| 41 | c_sync_calc_stream | paddle/fluid/operators/collective/c_sync_calc_stream_op.cu.cc<br />paddle/fluid/operators/collective/c_sync_calc_stream_op_xpu.cc |
| 42 | c_sync_comm_stream | paddle/fluid/operators/collective/c_sync_comm_stream_op.cu.cc<br />paddle/fluid/operators/collective/c_sync_comm_stream_op_xpu.cc |
| 43 | chunk_eval | paddle/fluid/operators/chunk_eval_op.cc |
| 44 | cinn_instruction_run | paddle/fluid/operators/cinn/cinn_instruction_run_op.cc<br />paddle/fluid/operators/cinn/cinn_instruction_run_op.cu.cc |
| 45 | cinn_launch | paddle/fluid/operators/cinn/cinn_launch_op.cc<br />paddle/fluid/operators/cinn/cinn_launch_op.cu.cc |
| 46 | class_center_sample | paddle/fluid/operators/class_center_sample_op.cu |
| 47 | collect_fpn_proposals | paddle/fluid/operators/detection/collect_fpn_proposals_op.cc<br />paddle/fluid/operators/detection/collect_fpn_proposals_op.cu |
| 48 | conv2d_inception_fusion | paddle/fluid/operators/fused/fusion_conv_inception_op.cu |
| 49 | correlation | paddle/fluid/operators/correlation_op.cc<br />paddle/fluid/operators/correlation_op.cu |
| 50 | correlation_grad | paddle/fluid/operators/correlation_op.cu |
| 51 | crf_decoding | paddle/fluid/operators/crf_decoding_op.cc |
| 52 | crop | paddle/fluid/operators/crop_op.cc |
| 53 | crop_grad | paddle/fluid/operators/crop_op.cc |
| 54 | cross_entropy | paddle/fluid/operators/cross_entropy_op.cc<br />paddle/fluid/operators/cross_entropy_op.cu |
| 55 | cross_entropy2 | paddle/fluid/operators/cross_entropy_op.cc<br />paddle/fluid/operators/cross_entropy_op.cu |
| 56 | cross_entropy_grad | paddle/fluid/operators/cross_entropy_op.cc<br />paddle/fluid/operators/cross_entropy_op.cu |
| 57 | cross_entropy_grad2 | paddle/fluid/operators/cross_entropy_op.cc<br />paddle/fluid/operators/cross_entropy_op.cu |
| 58 | ctc_align | paddle/fluid/operators/ctc_align_op.cc<br />paddle/fluid/operators/ctc_align_op.cu |
| 59 | cvm | paddle/fluid/operators/cvm_op.cc<br />paddle/fluid/operators/cvm_op.cu |
| 60 | cvm_grad | paddle/fluid/operators/cvm_op.cc<br />paddle/fluid/operators/cvm_op.cu |
| 61 | data_norm | paddle/fluid/operators/data_norm_op.cc<br />paddle/fluid/operators/data_norm_op.cu |
| 62 | data_norm_grad | paddle/fluid/operators/data_norm_op.cc<br />paddle/fluid/operators/data_norm_op.cu |
| 63 | deformable_psroi_pooling | paddle/fluid/operators/deformable_psroi_pooling_op.cc<br />paddle/fluid/operators/deformable_psroi_pooling_op.cu |
| 64 | deformable_psroi_pooling_grad | paddle/fluid/operators/deformable_psroi_pooling_op.cc<br />paddle/fluid/operators/deformable_psroi_pooling_op.cu |
| 65 | density_prior_box | paddle/fluid/operators/detection/density_prior_box_op.cc<br />paddle/fluid/operators/detection/density_prior_box_op.cu |
| 66 | dequantize_abs_max | paddle/fluid/operators/dequantize_abs_max_op.cc<br />paddle/fluid/operators/dequantize_abs_max_op.cu |
| 67 | dequantize_log | paddle/fluid/operators/dequantize_log_op.cc<br />paddle/fluid/operators/dequantize_log_op.cu |
| 68 | detection_map | paddle/fluid/operators/detection_map_op.cc |
| 69 | dgc_clip_by_norm | paddle/fluid/operators/dgc_clip_by_norm_op.cc<br />paddle/fluid/operators/dgc_clip_by_norm_op.cu |
| 70 | distributed_fused_lamb | paddle/fluid/operators/optimizers/distributed_fused_lamb_op.cc<br />paddle/fluid/operators/optimizers/distributed_fused_lamb_op.cu |
| 71 | distributed_lookup_table | paddle/fluid/operators/pscore/distributed_lookup_table_op.cc<br />paddle/fluid/operators/pscore/distributed_lookup_table_op.cu.cc |
| 72 | distributed_push_sparse | paddle/fluid/operators/pscore/distributed_push_sparse_op.cc<br />paddle/fluid/operators/pscore/distributed_push_sparse_op.cu.cc |
| 73 | dpsgd | paddle/fluid/operators/optimizers/dpsgd_op.cc |
| 74 | expand | paddle/fluid/operators/expand_op.cc |
| 75 | expand_grad | paddle/fluid/operators/expand_op.cc |
| 76 | fake_channel_wise_dequantize_max_abs | paddle/fluid/operators/fake_dequantize_op.cc<br />paddle/fluid/operators/fake_dequantize_op.cu |
| 77 | fake_channel_wise_quantize_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |
| 78 | fake_channel_wise_quantize_dequantize_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |
| 79 | fake_dequantize_max_abs | paddle/fluid/operators/fake_dequantize_op.cc<br />paddle/fluid/operators/fake_dequantize_op.cu |
| 80 | fake_quantize_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |
| 81 | fake_quantize_dequantize_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |
| 82 | fake_quantize_dequantize_moving_average_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |
| 83 | fake_quantize_moving_average_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |
| 84 | fake_quantize_range_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |
| 85 | faster_tokenizer | paddle/fluid/operators/string/faster_tokenizer_op.cc |
| 86 | fetch_v2 | paddle/fluid/operators/controlflow/fetch_v2_op.cc |
| 87 | fill_zeros_like | paddle/fluid/operators/fill_zeros_like_op.cc<br />paddle/fluid/operators/fill_zeros_like_op.cu.cc |
| 88 | fill_zeros_like2 | paddle/fluid/operators/fill_zeros_like_op.cc<br />paddle/fluid/operators/fill_zeros_like_op.cu.cc |
| 89 | flatten2 | paddle/fluid/operators/flatten_op.cc |
| 90 | flatten2_grad | paddle/fluid/operators/flatten_op.cc |
| 91 | fsp | paddle/fluid/operators/fsp_op.cc<br />paddle/fluid/operators/fsp_op.cu |
| 92 | fsp_grad | paddle/fluid/operators/fsp_op.cc<br />paddle/fluid/operators/fsp_op.cu |
| 93 | ftrl | paddle/fluid/operators/optimizers/ftrl_op.cc<br />paddle/fluid/operators/optimizers/ftrl_op.cu |
| 94 | fused_attention | paddle/fluid/operators/fused/fused_attention_op.cu |
| 95 | fused_attention_grad | paddle/fluid/operators/fused/fused_attention_op.cu |
| 96 | fused_elemwise_activation | paddle/fluid/operators/fused/fused_elemwise_activation_op.cc<br />paddle/fluid/operators/fused/fused_elemwise_activation_op.cu |
| 97 | fused_elemwise_activation_grad | paddle/fluid/operators/fused/fused_elemwise_activation_op.cc<br />paddle/fluid/operators/fused/fused_elemwise_activation_op.cu |
| 98 | fused_elemwise_add_activation | paddle/fluid/operators/fused/fused_elemwise_activation_op.cc<br />paddle/fluid/operators/fused/fused_elemwise_activation_op.cu |
| 99 | fused_elemwise_add_activation_grad | paddle/fluid/operators/fused/fused_elemwise_activation_op.cc<br />paddle/fluid/operators/fused/fused_elemwise_activation_op.cu |
| 100 | fused_embedding_fc_lstm | paddle/fluid/operators/fused/fused_embedding_fc_lstm_op.cc |
| 101 | fused_embedding_seq_pool | paddle/fluid/operators/fused/fused_embedding_seq_pool_op.cc |
| 102 | fused_embedding_seq_pool_grad | paddle/fluid/operators/fused/fused_embedding_seq_pool_op.cc |
| 103 | fused_feedforward | paddle/fluid/operators/fused/fused_feedforward_op.cu |
| 104 | fused_feedforward_grad | paddle/fluid/operators/fused/fused_feedforward_op.cu |
| 105 | fused_gate_attention | paddle/fluid/operators/fused/fused_gate_attention_op.cu |
| 106 | fused_gate_attention_grad | paddle/fluid/operators/fused/fused_gate_attention_op.cu |
| 107 | fused_multi_transformer | paddle/fluid/operators/fused/fused_multi_transformer_op.cu |
| 108 | fused_multi_transformer_int8 | paddle/fluid/operators/fused/fused_multi_transformer_int8_op.cu |
| 109 | fused_seqpool_cvm | paddle/fluid/operators/fused/fused_seqpool_cvm_op.cc<br />paddle/fluid/operators/fused/fused_seqpool_cvm_op.cu |
| 110 | fused_seqpool_cvm_grad | paddle/fluid/operators/fused/fused_seqpool_cvm_op.cc<br />paddle/fluid/operators/fused/fused_seqpool_cvm_op.cu |
| 111 | fused_token_prune | paddle/fluid/operators/fused_token_prune_op.cu |
| 112 | fusion_lstm | paddle/fluid/operators/fused/fusion_lstm_op.cc |
| 113 | fusion_seqpool_concat | paddle/fluid/operators/fused/fusion_seqpool_concat_op.cc |
| 114 | fusion_seqpool_cvm_concat | paddle/fluid/operators/fused/fusion_seqpool_cvm_concat_op.cc |
| 115 | generate_mask_labels | paddle/fluid/operators/detection/generate_mask_labels_op.cc |
| 116 | generate_proposal_labels | paddle/fluid/operators/detection/generate_proposal_labels_op.cc |
| 117 | generate_proposals | paddle/fluid/operators/detection/generate_proposals_op.cc |
| 118 | get_tensor_from_selected_rows | paddle/fluid/operators/get_tensor_from_selected_rows_op.cc |
| 119 | global_gather | paddle/fluid/operators/collective/global_gather_op.cc<br />paddle/fluid/operators/collective/global_gather_op.cu.cc |
| 120 | global_scatter | paddle/fluid/operators/collective/global_scatter_op.cc<br />paddle/fluid/operators/collective/global_scatter_op.cu.cc |
| 121 | gru | paddle/fluid/operators/gru_op.cc<br />paddle/fluid/operators/gru_op.cu.cc |
| 122 | gru_grad | paddle/fluid/operators/gru_op.cc<br />paddle/fluid/operators/gru_op.cu.cc |
| 123 | gru_unit | paddle/fluid/operators/gru_unit_op.cc<br />paddle/fluid/operators/gru_unit_op.cu |
| 124 | gru_unit_grad | paddle/fluid/operators/gru_unit_op.cc<br />paddle/fluid/operators/gru_unit_op.cu |
| 125 | hash | paddle/fluid/operators/hash_op.cc |
| 126 | hinge_loss | paddle/fluid/operators/hinge_loss_op.cc |
| 127 | hinge_loss_grad | paddle/fluid/operators/hinge_loss_op.cc |
| 128 | im2sequence | paddle/fluid/operators/im2sequence_op.cc |
| 129 | im2sequence_grad | paddle/fluid/operators/im2sequence_op.cc |
| 130 | iou_similarity | paddle/fluid/operators/detection/iou_similarity_op.cc<br />paddle/fluid/operators/detection/iou_similarity_op.cu<br />paddle/fluid/operators/detection/iou_similarity_op_xpu.cc |
| 131 | isinf | paddle/fluid/operators/isfinite_op.cc |
| 132 | isnan | paddle/fluid/operators/isfinite_op.cc |
| 133 | l1_norm | paddle/fluid/operators/l1_norm_op.cc |
| 134 | l1_norm_grad | paddle/fluid/operators/l1_norm_op.cc |
| 135 | linear_chain_crf | paddle/fluid/operators/linear_chain_crf_op.cc |
| 136 | linear_chain_crf_grad | paddle/fluid/operators/linear_chain_crf_op.cc |
| 137 | linear_interp | paddle/fluid/operators/interpolate_op.cc |
| 138 | linear_interp_grad | paddle/fluid/operators/interpolate_op.cc |
| 139 | load | paddle/fluid/operators/load_op.cc |
| 140 | load_combine | paddle/fluid/operators/load_combine_op.cc<br />paddle/fluid/operators/load_combine_op.cu<br />paddle/fluid/operators/load_combine_op_xpu.cc |
| 141 | load_sr | paddle/fluid/operators/load_op.cc |
| 142 | locality_aware_nms | paddle/fluid/operators/detection/locality_aware_nms_op.cc |
| 143 | lod_reset | paddle/fluid/operators/lod_reset_op.cc<br />paddle/fluid/operators/lod_reset_op.cu |
| 144 | lod_reset_grad | paddle/fluid/operators/lod_reset_op.cc<br />paddle/fluid/operators/lod_reset_op.cu |
| 145 | log_loss | paddle/fluid/operators/log_loss_op_xpu.cc |
| 146 | log_loss_grad | paddle/fluid/operators/log_loss_op_xpu.cc |
| 147 | logical_and | paddle/fluid/operators/controlflow/logicaland_op_xpu.cc |
| 148 | logical_or | paddle/fluid/operators/controlflow/logicalor_op_xpu.cc |
| 149 | logicalnot | paddle/fluid/operators/controlflow/logicalnot_op_xpu.cc |
| 150 | lookup_table | paddle/fluid/operators/lookup_table_op.cc |
| 151 | lookup_table_dequant | paddle/fluid/operators/lookup_table_dequant_op.cc |
| 152 | lookup_table_grad | paddle/fluid/operators/lookup_table_op.cc |
| 153 | lrn | paddle/fluid/operators/lrn_op.cc<br />paddle/fluid/operators/lrn_op.cu |
| 154 | lrn_grad | paddle/fluid/operators/lrn_op.cc<br />paddle/fluid/operators/lrn_op.cu |
| 155 | lstm | paddle/fluid/operators/lstm_op.cc<br />paddle/fluid/operators/lstm_op.cu.cc |
| 156 | lstm_grad | paddle/fluid/operators/lstm_op.cc<br />paddle/fluid/operators/lstm_op.cu.cc |
| 157 | margin_cross_entropy | paddle/fluid/operators/margin_cross_entropy_op.cu |
| 158 | margin_cross_entropy_grad | paddle/fluid/operators/margin_cross_entropy_op.cu |
| 159 | match_matrix_tensor | paddle/fluid/operators/match_matrix_tensor_op.cc |
| 160 | match_matrix_tensor_grad | paddle/fluid/operators/match_matrix_tensor_op.cc |
| 161 | mine_hard_examples | paddle/fluid/operators/detection/mine_hard_examples_op.cc |
| 162 | minus | paddle/fluid/operators/minus_op.cc |
| 163 | modified_huber_loss | paddle/fluid/operators/modified_huber_loss_op.cc<br />paddle/fluid/operators/modified_huber_loss_op.cu |
| 164 | modified_huber_loss_grad | paddle/fluid/operators/modified_huber_loss_op.cc<br />paddle/fluid/operators/modified_huber_loss_op.cu |
| 165 | moving_average_abs_max_scale | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |
| 166 | mp_allreduce_sum | paddle/fluid/operators/collective/mp_allreduce_sum_op.cc<br />paddle/fluid/operators/collective/mp_allreduce_sum_op.cu.cc<br />paddle/fluid/operators/collective/mp_allreduce_sum_op_xpu.cc |
| 167 | multiclass_nms | paddle/fluid/operators/detection/multiclass_nms_op.cc |
| 168 | multiclass_nms2 | paddle/fluid/operators/detection/multiclass_nms_op.cc |
| 169 | ncclAllReduce | paddle/fluid/operators/nccl/nccl_op.cu.cc |
| 170 | ncclBcast | paddle/fluid/operators/nccl/nccl_op.cu.cc |
| 171 | ncclReduce | paddle/fluid/operators/nccl/nccl_op.cu.cc |
| 172 | nce | paddle/fluid/operators/nce_op.cc |
| 173 | nce_grad | paddle/fluid/operators/nce_op.cc |
| 174 | nearest_interp | paddle/fluid/operators/interpolate_op.cc |
| 175 | nearest_interp_grad | paddle/fluid/operators/interpolate_op.cc |
| 176 | partial_allgather | paddle/fluid/operators/collective/partial_allgather_op.cc<br />paddle/fluid/operators/collective/partial_allgather_op.cu.cc |
| 177 | partial_concat | paddle/fluid/operators/partial_concat_op.cc<br />paddle/fluid/operators/partial_concat_op.cu |
| 178 | partial_concat_grad | paddle/fluid/operators/partial_concat_op.cc<br />paddle/fluid/operators/partial_concat_op.cu |
| 179 | partial_recv | paddle/fluid/operators/collective/partial_recv_op.cc<br />paddle/fluid/operators/collective/partial_recv_op.cu.cc |
| 180 | partial_send | paddle/fluid/operators/collective/partial_send_op.cc<br />paddle/fluid/operators/collective/partial_send_op.cu.cc |
| 181 | partial_sum | paddle/fluid/operators/partial_sum_op.cc |
| 182 | partial_sum_grad | paddle/fluid/operators/partial_sum_op.cc |
| 183 | polygon_box_transform | paddle/fluid/operators/detection/polygon_box_transform_op.cc<br />paddle/fluid/operators/detection/polygon_box_transform_op.cu |
| 184 | positive_negative_pair | paddle/fluid/operators/positive_negative_pair_op.cc |
| 185 | precision_recall | paddle/fluid/operators/metrics/precision_recall_op.cc |
| 186 | proximal_gd | paddle/fluid/operators/optimizers/proximal_gd_op.cc<br />paddle/fluid/operators/optimizers/proximal_gd_op.cu |
| 187 | pull_box_extended_sparse | paddle/fluid/operators/pull_box_extended_sparse_op.cc<br />paddle/fluid/operators/pull_box_extended_sparse_op.cu |
| 188 | pull_box_sparse | paddle/fluid/operators/pull_box_sparse_op.cc<br />paddle/fluid/operators/pull_box_sparse_op.kps |
| 189 | pull_gpups_sparse | paddle/fluid/operators/pull_gpups_sparse_op.cc<br />paddle/fluid/operators/pull_gpups_sparse_op.cu |
| 190 | pull_sparse | paddle/fluid/operators/pull_sparse_op.cc |
| 191 | pull_sparse_v2 | paddle/fluid/operators/pull_sparse_v2_op.cc |
| 192 | push_box_extended_sparse | paddle/fluid/operators/pull_box_extended_sparse_op.cc<br />paddle/fluid/operators/pull_box_extended_sparse_op.cu |
| 193 | push_box_sparse | paddle/fluid/operators/pull_box_sparse_op.cc<br />paddle/fluid/operators/pull_box_sparse_op.kps |
| 194 | push_dense | paddle/fluid/operators/push_dense_op.cc |
| 195 | push_gpups_sparse | paddle/fluid/operators/pull_gpups_sparse_op.cc<br />paddle/fluid/operators/pull_gpups_sparse_op.cu |
| 196 | push_sparse | paddle/fluid/operators/pull_sparse_op.cc |
| 197 | push_sparse_v2 | paddle/fluid/operators/pull_sparse_v2_op.cc |
| 198 | pyramid_hash | paddle/fluid/operators/pyramid_hash_op.cc |
| 199 | pyramid_hash_grad | paddle/fluid/operators/pyramid_hash_op.cc |
| 200 | quantize_linear | paddle/fluid/operators/quantize_linear_op.cc<br />paddle/fluid/operators/quantize_linear_op.cu |
| 201 | rank_attention | paddle/fluid/operators/rank_attention_op.cc<br />paddle/fluid/operators/rank_attention_op.cu |
| 202 | rank_attention_grad | paddle/fluid/operators/rank_attention_op.cu |
| 203 | rank_loss | paddle/fluid/operators/rank_loss_op.cc |
| 204 | rank_loss_grad | paddle/fluid/operators/rank_loss_op.cc |
| 205 | recv_v2 | paddle/fluid/operators/collective/recv_v2_op.cc<br />paddle/fluid/operators/collective/recv_v2_op.cu.cc |
| 206 | resnet_basic_block | paddle/fluid/operators/fused/resnet_basic_block_op_xpu.cc |
| 207 | resnet_basic_block_grad | paddle/fluid/operators/fused/resnet_basic_block_op_xpu.cc |
| 208 | resnet_unit | paddle/fluid/operators/fused/resnet_unit_op.cu<br />paddle/fluid/operators/fused/resnet_unit_op_xpu.cc |
| 209 | resnet_unit_grad | paddle/fluid/operators/fused/resnet_unit_op.cu<br />paddle/fluid/operators/fused/resnet_unit_op_xpu.cc |
| 210 | retinanet_detection_output | paddle/fluid/operators/detection/retinanet_detection_output_op.cc |
| 211 | retinanet_target_assign | paddle/fluid/operators/detection/rpn_target_assign_op.cc |
| 212 | row_conv | paddle/fluid/operators/row_conv_op.cc<br />paddle/fluid/operators/row_conv_op.cu |
| 213 | row_conv_grad | paddle/fluid/operators/row_conv_op.cc<br />paddle/fluid/operators/row_conv_op.cu |
| 214 | rpn_target_assign | paddle/fluid/operators/detection/rpn_target_assign_op.cc |
| 215 | run_program | paddle/fluid/operators/run_program_op.cc<br />paddle/fluid/operators/run_program_op.cu |
| 216 | run_program_grad | paddle/fluid/operators/run_program_op.cc<br />paddle/fluid/operators/run_program_op.cu |
| 217 | sampling_id | paddle/fluid/operators/sampling_id_op.cc<br />paddle/fluid/operators/sampling_id_op.cu<br />paddle/fluid/operators/sampling_id_op_xpu.cc |
| 218 | save | paddle/fluid/operators/save_op.cc |
| 219 | save_combine_tensor | paddle/fluid/operators/save_combine_op.cc<br />paddle/fluid/operators/save_combine_op.cu |
| 220 | save_combine_vocab | paddle/fluid/operators/save_combine_op.cc<br />paddle/fluid/operators/save_combine_op.cu |
| 221 | save_sr | paddle/fluid/operators/save_op.cc |
| 222 | seed | paddle/fluid/operators/seed_op.cc<br />paddle/fluid/operators/seed_op.cu |
| 223 | send_and_recv | paddle/fluid/operators/pscore/send_and_recv_op.cc |
| 224 | send_v2 | paddle/fluid/operators/collective/send_v2_op.cc<br />paddle/fluid/operators/collective/send_v2_op.cu.cc |
| 225 | sequence_concat | paddle/fluid/operators/sequence_ops/sequence_concat_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_concat_op.cu.cc |
| 226 | sequence_concat_grad | paddle/fluid/operators/sequence_ops/sequence_concat_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_concat_op.cu.cc |
| 227 | sequence_conv | paddle/fluid/operators/sequence_ops/sequence_conv_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_conv_op.cu.cc<br />paddle/fluid/operators/sequence_ops/sequence_conv_op_xpu.cc |
| 228 | sequence_conv_grad | paddle/fluid/operators/sequence_ops/sequence_conv_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_conv_op.cu.cc<br />paddle/fluid/operators/sequence_ops/sequence_conv_op_xpu.cc |
| 229 | sequence_enumerate | paddle/fluid/operators/sequence_ops/sequence_enumerate_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_enumerate_op.cu |
| 230 | sequence_erase | paddle/fluid/operators/sequence_ops/sequence_erase_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_erase_op.cu |
| 231 | sequence_expand | paddle/fluid/operators/sequence_ops/sequence_expand_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_expand_op.cu |
| 232 | sequence_expand_as | paddle/fluid/operators/sequence_ops/sequence_expand_as_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_expand_as_op.cu |
| 233 | sequence_expand_as_grad | paddle/fluid/operators/sequence_ops/sequence_expand_as_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_expand_as_op.cu |
| 234 | sequence_expand_grad | paddle/fluid/operators/sequence_ops/sequence_expand_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_expand_op.cu |
| 235 | sequence_pad | paddle/fluid/operators/sequence_ops/sequence_pad_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_pad_op.cu |
| 236 | sequence_pad_grad | paddle/fluid/operators/sequence_ops/sequence_pad_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_pad_op.cu |
| 237 | sequence_reshape | paddle/fluid/operators/sequence_ops/sequence_reshape_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_reshape_op.cu |
| 238 | sequence_reshape_grad | paddle/fluid/operators/sequence_ops/sequence_reshape_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_reshape_op.cu |
| 239 | sequence_reverse | paddle/fluid/operators/sequence_ops/sequence_reverse_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_reverse_op.cu |
| 240 | sequence_scatter | paddle/fluid/operators/sequence_ops/sequence_scatter_op.cc |
| 241 | sequence_scatter_grad | paddle/fluid/operators/sequence_ops/sequence_scatter_op.cc |
| 242 | sequence_slice | paddle/fluid/operators/sequence_ops/sequence_slice_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_slice_op.cu |
| 243 | sequence_slice_grad | paddle/fluid/operators/sequence_ops/sequence_slice_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_slice_op.cu |
| 244 | sequence_softmax | paddle/fluid/operators/sequence_ops/sequence_softmax_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_softmax_op.cu |
| 245 | sequence_softmax_grad | paddle/fluid/operators/sequence_ops/sequence_softmax_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_softmax_op.cu |
| 246 | sequence_unpad | paddle/fluid/operators/sequence_ops/sequence_unpad_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_unpad_op.cu<br />paddle/fluid/operators/sequence_ops/sequence_unpad_op_xpu.cc |
| 247 | sequence_unpad_grad | paddle/fluid/operators/sequence_ops/sequence_unpad_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_unpad_op.cu |
| 248 | share_data | paddle/fluid/operators/share_data_op.cc<br />paddle/fluid/operators/share_data_op.cu |
| 249 | shuffle_channel | paddle/fluid/operators/shuffle_channel_op.cc<br />paddle/fluid/operators/shuffle_channel_op.cu |
| 250 | shuffle_channel_grad | paddle/fluid/operators/shuffle_channel_op.cc<br />paddle/fluid/operators/shuffle_channel_op.cu |
| 251 | similarity_focus | paddle/fluid/operators/similarity_focus_op.cc |
| 252 | soft_relu | paddle/fluid/operators/activation_op.cc<br />paddle/fluid/operators/soft_relu_op.cu |
| 253 | soft_relu_grad | paddle/fluid/operators/soft_relu_op.cu |
| 254 | sparse_attention | paddle/fluid/operators/sparse_attention_op.cu |
| 255 | sparse_attention_grad | paddle/fluid/operators/sparse_attention_op.cu |
| 256 | sparse_momentum | paddle/fluid/operators/optimizers/sparse_momentum_op.cc<br />paddle/fluid/operators/optimizers/sparse_momentum_op.cu |
| 257 | spp | paddle/fluid/operators/spp_op.cc<br />paddle/fluid/operators/spp_op.cu.cc |
| 258 | spp_grad | paddle/fluid/operators/spp_op.cc<br />paddle/fluid/operators/spp_op.cu.cc |
| 259 | stft_grad | paddle/fluid/operators/stft_op.cc |
| 260 | straight_through_estimator_grad | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |
| 261 | sync_batch_norm | paddle/fluid/operators/sync_batch_norm_op.cu |
| 262 | sync_batch_norm_coo | paddle/fluid/operators/sync_batch_norm_op.cu |
| 263 | sync_batch_norm_coo_grad | paddle/fluid/operators/sync_batch_norm_op.cu |
| 264 | sync_batch_norm_grad | paddle/fluid/operators/sync_batch_norm_op.cu |
| 265 | tdm_child | paddle/fluid/operators/tdm_child_op.cc |
| 266 | tdm_sampler | paddle/fluid/operators/tdm_sampler_op.cc |
| 267 | teacher_student_sigmoid_loss | paddle/fluid/operators/teacher_student_sigmoid_loss_op.cc |
| 268 | teacher_student_sigmoid_loss_grad | paddle/fluid/operators/teacher_student_sigmoid_loss_op.cc |
| 269 | temporal_shift | paddle/fluid/operators/temporal_shift_op.cu |
| 270 | temporal_shift_grad | paddle/fluid/operators/temporal_shift_op.cu |
| 271 | top_k | paddle/fluid/operators/top_k_op.cc |
| 272 | top_k_grad | paddle/fluid/operators/top_k_op.cc |
| 273 | trilinear_interp | paddle/fluid/operators/interpolate_op.cc |
| 274 | trilinear_interp_grad | paddle/fluid/operators/interpolate_op.cc |
| 275 | uniform_random_batch_size_like | paddle/fluid/operators/uniform_random_batch_size_like_op.cc<br />paddle/fluid/operators/uniform_random_batch_size_like_op.cu |
| 276 | uniform_random_inplace | paddle/fluid/operators/uniform_random_inplace_op_xpu.cc |
| 277 | uniform_random_inplace_grad | paddle/fluid/operators/uniform_random_inplace_op_xpu.cc |
| 278 | unique_with_counts | paddle/fluid/operators/unique_with_counts_op.cc |
| 279 | unzip | paddle/fluid/operators/unzip_op.cc<br />paddle/fluid/operators/unzip_op.cu |
| 280 | unzip_grad | paddle/fluid/operators/unzip_op.cc<br />paddle/fluid/operators/unzip_op.cu |
| 281 | var_conv_2d | paddle/fluid/operators/var_conv_2d_op.cc |
| 282 | var_conv_2d_grad | paddle/fluid/operators/var_conv_2d_op.cc |
| 283 | yolo_box_head | paddle/fluid/operators/fused/yolo_box_head_op.cu |
| 284 | yolo_box_post | paddle/fluid/operators/fused/yolo_box_post_op.cu |
