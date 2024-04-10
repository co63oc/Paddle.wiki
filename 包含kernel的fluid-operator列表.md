| | op | file |
| - | - | - |
| 1 | act_type | paddle/fluid/operators/activation_op.cc |
| 2 | soft_relu | paddle/fluid/operators/activation_op.cc<br />paddle/fluid/operators/soft_relu_op.cu |
| 3 | add_position_encoding | paddle/fluid/operators/add_position_encoding_op.cc |
| 4 | add_position_encoding_grad | paddle/fluid/operators/add_position_encoding_op.cc |
| 5 | affine_channel | paddle/fluid/operators/affine_channel_op.cc<br />paddle/fluid/operators/affine_channel_op.cu<br />paddle/fluid/operators/affine_channel_op_xpu.cc |
| 6 | affine_channel_grad | paddle/fluid/operators/affine_channel_op.cc<br />paddle/fluid/operators/affine_channel_op.cu<br />paddle/fluid/operators/affine_channel_op_xpu.cc |
| 7 | attention_lstm | paddle/fluid/operators/attention_lstm_op.cc |
| 8 | batch_fc | paddle/fluid/operators/batch_fc_op.cc<br />paddle/fluid/operators/batch_fc_op.cu |
| 9 | batch_fc_grad | paddle/fluid/operators/batch_fc_op.cu |
| 10 | beam_search_decode | paddle/fluid/operators/beam_search_decode_op.cc<br />paddle/fluid/operators/beam_search_decode_op.cu.cc<br />paddle/fluid/operators/beam_search_decode_op_xpu.cc |
| 11 | beam_search | paddle/fluid/operators/beam_search_op.cc<br />paddle/fluid/operators/beam_search_op.cu.cc<br />paddle/fluid/operators/beam_search_op_xpu.cc |
| 12 | bilateral_slice | paddle/fluid/operators/bilateral_slice_op.cc<br />paddle/fluid/operators/bilateral_slice_op.cu |
| 13 | bilateral_slice_grad | paddle/fluid/operators/bilateral_slice_op.cu |
| 14 | bpr_loss | paddle/fluid/operators/bpr_loss_op.cc |
| 15 | bpr_loss_grad | paddle/fluid/operators/bpr_loss_op.cc |
| 16 | chunk_eval | paddle/fluid/operators/chunk_eval_op.cc |
| 17 | cinn_instruction_run | paddle/fluid/operators/cinn/cinn_instruction_run_op.cc<br />paddle/fluid/operators/cinn/cinn_instruction_run_op.cu.cc |
| 18 | cinn_launch | paddle/fluid/operators/cinn/cinn_launch_op.cc<br />paddle/fluid/operators/cinn/cinn_launch_op.cu.cc |
| 19 | class_center_sample | paddle/fluid/operators/class_center_sample_op.cu |
| 20 | alltoall | paddle/fluid/operators/collective/alltoall_op.cc<br />paddle/fluid/operators/collective/alltoall_op.cu.cc |
| 21 | barrier | paddle/fluid/operators/collective/barrier_op.cc<br />paddle/fluid/operators/collective/barrier_op.cu.cc |
| 22 | c_allgather | paddle/fluid/operators/collective/c_allgather_op.cc<br />paddle/fluid/operators/collective/c_allgather_op.cu.cc<br />paddle/fluid/operators/collective/c_allgather_op_xpu.cc |
| 23 | c_allreduce_avg | paddle/fluid/operators/collective/c_allreduce_avg_op.cu.cc |
| 24 | c_allreduce_max | paddle/fluid/operators/collective/c_allreduce_max_op.cc<br />paddle/fluid/operators/collective/c_allreduce_max_op.cu.cc<br />paddle/fluid/operators/collective/c_allreduce_max_op_xpu.cc |
| 25 | c_allreduce_min | paddle/fluid/operators/collective/c_allreduce_min_op.cc<br />paddle/fluid/operators/collective/c_allreduce_min_op.cu.cc<br />paddle/fluid/operators/collective/c_allreduce_min_op_xpu.cc |
| 26 | c_allreduce_prod | paddle/fluid/operators/collective/c_allreduce_prod_op.cc<br />paddle/fluid/operators/collective/c_allreduce_prod_op.cu.cc<br />paddle/fluid/operators/collective/c_allreduce_prod_op_xpu.cc |
| 27 | c_allreduce_sum | paddle/fluid/operators/collective/c_allreduce_sum_op.cc<br />paddle/fluid/operators/collective/c_allreduce_sum_op.cu.cc<br />paddle/fluid/operators/collective/c_allreduce_sum_op_xpu.cc |
| 28 | c_broadcast | paddle/fluid/operators/collective/c_broadcast_op.cc<br />paddle/fluid/operators/collective/c_broadcast_op.cu.cc<br />paddle/fluid/operators/collective/c_broadcast_op_xpu.cc |
| 29 | c_comm_init_all | paddle/fluid/operators/collective/c_comm_init_all_op.cu.cc<br />paddle/fluid/operators/collective/c_comm_init_all_op_xpu.cc |
| 30 | c_concat | paddle/fluid/operators/collective/c_concat_op.cc<br />paddle/fluid/operators/collective/c_concat_op.cu.cc<br />paddle/fluid/operators/collective/c_concat_op_xpu.cc |
| 31 | c_reduce_avg | paddle/fluid/operators/collective/c_reduce_avg_op.cu.cc |
| 32 | c_reduce_max | paddle/fluid/operators/collective/c_reduce_max_op.cc<br />paddle/fluid/operators/collective/c_reduce_max_op.cu.cc<br />paddle/fluid/operators/collective/c_reduce_max_op_xpu.cc |
| 33 | c_reduce_min | paddle/fluid/operators/collective/c_reduce_min_op.cc<br />paddle/fluid/operators/collective/c_reduce_min_op.cu.cc<br />paddle/fluid/operators/collective/c_reduce_min_op_xpu.cc |
| 34 | c_reduce_prod | paddle/fluid/operators/collective/c_reduce_prod_op.cc<br />paddle/fluid/operators/collective/c_reduce_prod_op.cu.cc<br />paddle/fluid/operators/collective/c_reduce_prod_op_xpu.cc |
| 35 | c_reduce_sum | paddle/fluid/operators/collective/c_reduce_sum_op.cc<br />paddle/fluid/operators/collective/c_reduce_sum_op.cu.cc<br />paddle/fluid/operators/collective/c_reduce_sum_op_xpu.cc |
| 36 | c_reducescatter | paddle/fluid/operators/collective/c_reducescatter_op.cc<br />paddle/fluid/operators/collective/c_reducescatter_op.cu.cc |
| 37 | c_scatter | paddle/fluid/operators/collective/c_scatter_op.cc<br />paddle/fluid/operators/collective/c_scatter_op.cu.cc |
| 38 | c_softmax_with_cross_entropy | paddle/fluid/operators/collective/c_softmax_with_cross_entropy_op.cc<br />paddle/fluid/operators/collective/c_softmax_with_cross_entropy_op.cu<br />paddle/fluid/operators/collective/c_softmax_with_cross_entropy_op_xpu.cc |
| 39 | c_softmax_with_cross_entropy_grad | paddle/fluid/operators/collective/c_softmax_with_cross_entropy_op.cu<br />paddle/fluid/operators/collective/c_softmax_with_cross_entropy_op_xpu.cc |
| 40 | c_sync_calc_stream | paddle/fluid/operators/collective/c_sync_calc_stream_op.cu.cc<br />paddle/fluid/operators/collective/c_sync_calc_stream_op_xpu.cc |
| 41 | c_sync_comm_stream | paddle/fluid/operators/collective/c_sync_comm_stream_op.cu.cc<br />paddle/fluid/operators/collective/c_sync_comm_stream_op_xpu.cc |
| 42 | global_gather | paddle/fluid/operators/collective/global_gather_op.cc<br />paddle/fluid/operators/collective/global_gather_op.cu.cc |
| 43 | global_scatter | paddle/fluid/operators/collective/global_scatter_op.cc<br />paddle/fluid/operators/collective/global_scatter_op.cu.cc |
| 44 | mp_allreduce_sum | paddle/fluid/operators/collective/mp_allreduce_sum_op.cc<br />paddle/fluid/operators/collective/mp_allreduce_sum_op.cu.cc<br />paddle/fluid/operators/collective/mp_allreduce_sum_op_xpu.cc |
| 45 | partial_allgather | paddle/fluid/operators/collective/partial_allgather_op.cc<br />paddle/fluid/operators/collective/partial_allgather_op.cu.cc |
| 46 | partial_recv | paddle/fluid/operators/collective/partial_recv_op.cc<br />paddle/fluid/operators/collective/partial_recv_op.cu.cc |
| 47 | partial_send | paddle/fluid/operators/collective/partial_send_op.cc<br />paddle/fluid/operators/collective/partial_send_op.cu.cc |
| 48 | recv_v2 | paddle/fluid/operators/collective/recv_v2_op.cc<br />paddle/fluid/operators/collective/recv_v2_op.cu.cc |
| 49 | send_v2 | paddle/fluid/operators/collective/send_v2_op.cc<br />paddle/fluid/operators/collective/send_v2_op.cu.cc |
| 50 | fetch_v2 | paddle/fluid/operators/controlflow/fetch_v2_op.cc |
| 51 | logical_and | paddle/fluid/operators/controlflow/logicaland_op_xpu.cc |
| 52 | logicalnot | paddle/fluid/operators/controlflow/logicalnot_op_xpu.cc |
| 53 | logical_or | paddle/fluid/operators/controlflow/logicalor_op_xpu.cc |
| 54 | correlation | paddle/fluid/operators/correlation_op.cc<br />paddle/fluid/operators/correlation_op.cu |
| 55 | correlation_grad | paddle/fluid/operators/correlation_op.cu |
| 56 | crf_decoding | paddle/fluid/operators/crf_decoding_op.cc |
| 57 | crop | paddle/fluid/operators/crop_op.cc |
| 58 | crop_grad | paddle/fluid/operators/crop_op.cc |
| 59 | cross_entropy | paddle/fluid/operators/cross_entropy_op.cc<br />paddle/fluid/operators/cross_entropy_op.cu |
| 60 | cross_entropy_grad | paddle/fluid/operators/cross_entropy_op.cc<br />paddle/fluid/operators/cross_entropy_op.cu |
| 61 | cross_entropy2 | paddle/fluid/operators/cross_entropy_op.cc<br />paddle/fluid/operators/cross_entropy_op.cu |
| 62 | cross_entropy_grad2 | paddle/fluid/operators/cross_entropy_op.cc<br />paddle/fluid/operators/cross_entropy_op.cu |
| 63 | ctc_align | paddle/fluid/operators/ctc_align_op.cc<br />paddle/fluid/operators/ctc_align_op.cu |
| 64 | cvm | paddle/fluid/operators/cvm_op.cc<br />paddle/fluid/operators/cvm_op.cu |
| 65 | cvm_grad | paddle/fluid/operators/cvm_op.cc<br />paddle/fluid/operators/cvm_op.cu |
| 66 | data_norm | paddle/fluid/operators/data_norm_op.cc<br />paddle/fluid/operators/data_norm_op.cu |
| 67 | data_norm_grad | paddle/fluid/operators/data_norm_op.cc<br />paddle/fluid/operators/data_norm_op.cu |
| 68 | deformable_psroi_pooling | paddle/fluid/operators/deformable_psroi_pooling_op.cc<br />paddle/fluid/operators/deformable_psroi_pooling_op.cu |
| 69 | deformable_psroi_pooling_grad | paddle/fluid/operators/deformable_psroi_pooling_op.cc<br />paddle/fluid/operators/deformable_psroi_pooling_op.cu |
| 70 | dequantize_abs_max | paddle/fluid/operators/dequantize_abs_max_op.cc<br />paddle/fluid/operators/dequantize_abs_max_op.cu |
| 71 | dequantize_log | paddle/fluid/operators/dequantize_log_op.cc<br />paddle/fluid/operators/dequantize_log_op.cu |
| 72 | bipartite_match | paddle/fluid/operators/detection/bipartite_match_op.cc |
| 73 | box_clip | paddle/fluid/operators/detection/box_clip_op.cc<br />paddle/fluid/operators/detection/box_clip_op.cu |
| 74 | box_decoder_and_assign | paddle/fluid/operators/detection/box_decoder_and_assign_op.cc<br />paddle/fluid/operators/detection/box_decoder_and_assign_op.cu |
| 75 | collect_fpn_proposals | paddle/fluid/operators/detection/collect_fpn_proposals_op.cc<br />paddle/fluid/operators/detection/collect_fpn_proposals_op.cu |
| 76 | density_prior_box | paddle/fluid/operators/detection/density_prior_box_op.cc<br />paddle/fluid/operators/detection/density_prior_box_op.cu |
| 77 | generate_mask_labels | paddle/fluid/operators/detection/generate_mask_labels_op.cc |
| 78 | generate_proposal_labels | paddle/fluid/operators/detection/generate_proposal_labels_op.cc |
| 79 | generate_proposals | paddle/fluid/operators/detection/generate_proposals_op.cc |
| 80 | iou_similarity | paddle/fluid/operators/detection/iou_similarity_op.cc<br />paddle/fluid/operators/detection/iou_similarity_op.cu<br />paddle/fluid/operators/detection/iou_similarity_op_xpu.cc |
| 81 | locality_aware_nms | paddle/fluid/operators/detection/locality_aware_nms_op.cc |
| 82 | mine_hard_examples | paddle/fluid/operators/detection/mine_hard_examples_op.cc |
| 83 | multiclass_nms | paddle/fluid/operators/detection/multiclass_nms_op.cc |
| 84 | multiclass_nms2 | paddle/fluid/operators/detection/multiclass_nms_op.cc |
| 85 | polygon_box_transform | paddle/fluid/operators/detection/polygon_box_transform_op.cc<br />paddle/fluid/operators/detection/polygon_box_transform_op.cu |
| 86 | retinanet_detection_output | paddle/fluid/operators/detection/retinanet_detection_output_op.cc |
| 87 | rpn_target_assign | paddle/fluid/operators/detection/rpn_target_assign_op.cc |
| 88 | retinanet_target_assign | paddle/fluid/operators/detection/rpn_target_assign_op.cc |
| 89 | detection_map | paddle/fluid/operators/detection_map_op.cc |
| 90 | dgc_clip_by_norm | paddle/fluid/operators/dgc_clip_by_norm_op.cc<br />paddle/fluid/operators/dgc_clip_by_norm_op.cu |
| 91 | expand | paddle/fluid/operators/expand_op.cc |
| 92 | expand_grad | paddle/fluid/operators/expand_op.cc |
| 93 | fake_dequantize_max_abs | paddle/fluid/operators/fake_dequantize_op.cc<br />paddle/fluid/operators/fake_dequantize_op.cu |
| 94 | fake_channel_wise_dequantize_max_abs | paddle/fluid/operators/fake_dequantize_op.cc<br />paddle/fluid/operators/fake_dequantize_op.cu |
| 95 | fake_quantize_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |
| 96 | fake_quantize_dequantize_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |
| 97 | fake_quantize_range_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |
| 98 | fake_quantize_moving_average_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |
| 99 | fake_quantize_dequantize_moving_average_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |
| 100 | fake_channel_wise_quantize_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |
| 101 | moving_average_abs_max_scale | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |
| 102 | straight_through_estimator_grad | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |
| 103 | fake_channel_wise_quantize_dequantize_abs_max | paddle/fluid/operators/fake_quantize_op.cc<br />paddle/fluid/operators/fake_quantize_op.cu |
| 104 | fill_zeros_like | paddle/fluid/operators/fill_zeros_like_op.cc<br />paddle/fluid/operators/fill_zeros_like_op.cu.cc |
| 105 | fill_zeros_like2 | paddle/fluid/operators/fill_zeros_like_op.cc<br />paddle/fluid/operators/fill_zeros_like_op.cu.cc |
| 106 | flatten2 | paddle/fluid/operators/flatten_op.cc |
| 107 | flatten2_grad | paddle/fluid/operators/flatten_op.cc |
| 108 | fsp | paddle/fluid/operators/fsp_op.cc<br />paddle/fluid/operators/fsp_op.cu |
| 109 | fsp_grad | paddle/fluid/operators/fsp_op.cc<br />paddle/fluid/operators/fsp_op.cu |
| 110 | fused_attention | paddle/fluid/operators/fused/fused_attention_op.cu |
| 111 | fused_attention_grad | paddle/fluid/operators/fused/fused_attention_op.cu |
| 112 | fused_elemwise_activation | paddle/fluid/operators/fused/fused_elemwise_activation_op.cc<br />paddle/fluid/operators/fused/fused_elemwise_activation_op.cu |
| 113 | fused_elemwise_activation_grad | paddle/fluid/operators/fused/fused_elemwise_activation_op.cc<br />paddle/fluid/operators/fused/fused_elemwise_activation_op.cu |
| 114 | fused_elemwise_add_activation | paddle/fluid/operators/fused/fused_elemwise_activation_op.cc<br />paddle/fluid/operators/fused/fused_elemwise_activation_op.cu |
| 115 | fused_elemwise_add_activation_grad | paddle/fluid/operators/fused/fused_elemwise_activation_op.cc<br />paddle/fluid/operators/fused/fused_elemwise_activation_op.cu |
| 116 | fused_embedding_fc_lstm | paddle/fluid/operators/fused/fused_embedding_fc_lstm_op.cc |
| 117 | fused_embedding_seq_pool | paddle/fluid/operators/fused/fused_embedding_seq_pool_op.cc |
| 118 | fused_embedding_seq_pool_grad | paddle/fluid/operators/fused/fused_embedding_seq_pool_op.cc |
| 119 | fused_feedforward | paddle/fluid/operators/fused/fused_feedforward_op.cu |
| 120 | fused_feedforward_grad | paddle/fluid/operators/fused/fused_feedforward_op.cu |
| 121 | fused_gate_attention | paddle/fluid/operators/fused/fused_gate_attention_op.cu |
| 122 | fused_gate_attention_grad | paddle/fluid/operators/fused/fused_gate_attention_op.cu |
| 123 | fused_multi_transformer_int8 | paddle/fluid/operators/fused/fused_multi_transformer_int8_op.cu |
| 124 | fused_multi_transformer | paddle/fluid/operators/fused/fused_multi_transformer_op.cu |
| 125 | fused_seqpool_cvm | paddle/fluid/operators/fused/fused_seqpool_cvm_op.cc<br />paddle/fluid/operators/fused/fused_seqpool_cvm_op.cu |
| 126 | fused_seqpool_cvm_grad | paddle/fluid/operators/fused/fused_seqpool_cvm_op.cc<br />paddle/fluid/operators/fused/fused_seqpool_cvm_op.cu |
| 127 | conv2d_inception_fusion | paddle/fluid/operators/fused/fusion_conv_inception_op.cu |
| 128 | fusion_lstm | paddle/fluid/operators/fused/fusion_lstm_op.cc |
| 129 | fusion_seqpool_concat | paddle/fluid/operators/fused/fusion_seqpool_concat_op.cc |
| 130 | fusion_seqpool_cvm_concat | paddle/fluid/operators/fused/fusion_seqpool_cvm_concat_op.cc |
| 131 | resnet_basic_block | paddle/fluid/operators/fused/resnet_basic_block_op_xpu.cc |
| 132 | resnet_basic_block_grad | paddle/fluid/operators/fused/resnet_basic_block_op_xpu.cc |
| 133 | resnet_unit | paddle/fluid/operators/fused/resnet_unit_op.cu<br />paddle/fluid/operators/fused/resnet_unit_op_xpu.cc |
| 134 | resnet_unit_grad | paddle/fluid/operators/fused/resnet_unit_op.cu<br />paddle/fluid/operators/fused/resnet_unit_op_xpu.cc |
| 135 | yolo_box_head | paddle/fluid/operators/fused/yolo_box_head_op.cu |
| 136 | yolo_box_post | paddle/fluid/operators/fused/yolo_box_post_op.cu |
| 137 | fused_token_prune | paddle/fluid/operators/fused_token_prune_op.cu |
| 138 | get_tensor_from_selected_rows | paddle/fluid/operators/get_tensor_from_selected_rows_op.cc |
| 139 | gru | paddle/fluid/operators/gru_op.cc<br />paddle/fluid/operators/gru_op.cu.cc |
| 140 | gru_grad | paddle/fluid/operators/gru_op.cc<br />paddle/fluid/operators/gru_op.cu.cc |
| 141 | gru_unit | paddle/fluid/operators/gru_unit_op.cc<br />paddle/fluid/operators/gru_unit_op.cu |
| 142 | gru_unit_grad | paddle/fluid/operators/gru_unit_op.cc<br />paddle/fluid/operators/gru_unit_op.cu |
| 143 | hash | paddle/fluid/operators/hash_op.cc |
| 144 | hinge_loss | paddle/fluid/operators/hinge_loss_op.cc |
| 145 | hinge_loss_grad | paddle/fluid/operators/hinge_loss_op.cc |
| 146 | im2sequence | paddle/fluid/operators/im2sequence_op.cc |
| 147 | im2sequence_grad | paddle/fluid/operators/im2sequence_op.cc |
| 148 | bilinear_interp | paddle/fluid/operators/interpolate_op.cc |
| 149 | bilinear_interp_grad | paddle/fluid/operators/interpolate_op.cc |
| 150 | nearest_interp | paddle/fluid/operators/interpolate_op.cc |
| 151 | nearest_interp_grad | paddle/fluid/operators/interpolate_op.cc |
| 152 | trilinear_interp | paddle/fluid/operators/interpolate_op.cc |
| 153 | trilinear_interp_grad | paddle/fluid/operators/interpolate_op.cc |
| 154 | linear_interp | paddle/fluid/operators/interpolate_op.cc |
| 155 | linear_interp_grad | paddle/fluid/operators/interpolate_op.cc |
| 156 | bicubic_interp | paddle/fluid/operators/interpolate_op.cc |
| 157 | bicubic_interp_grad | paddle/fluid/operators/interpolate_op.cc |
| 158 | isinf | paddle/fluid/operators/isfinite_op.cc |
| 159 | isnan | paddle/fluid/operators/isfinite_op.cc |
| 160 | l1_norm | paddle/fluid/operators/l1_norm_op.cc |
| 161 | l1_norm_grad | paddle/fluid/operators/l1_norm_op.cc |
| 162 | linear_chain_crf | paddle/fluid/operators/linear_chain_crf_op.cc |
| 163 | linear_chain_crf_grad | paddle/fluid/operators/linear_chain_crf_op.cc |
| 164 | load_combine | paddle/fluid/operators/load_combine_op.cc<br />paddle/fluid/operators/load_combine_op.cu<br />paddle/fluid/operators/load_combine_op_xpu.cc |
| 165 | load | paddle/fluid/operators/load_op.cc |
| 166 | load_sr | paddle/fluid/operators/load_op.cc |
| 167 | lod_reset | paddle/fluid/operators/lod_reset_op.cc<br />paddle/fluid/operators/lod_reset_op.cu |
| 168 | lod_reset_grad | paddle/fluid/operators/lod_reset_op.cc<br />paddle/fluid/operators/lod_reset_op.cu |
| 169 | log_loss | paddle/fluid/operators/log_loss_op_xpu.cc |
| 170 | log_loss_grad | paddle/fluid/operators/log_loss_op_xpu.cc |
| 171 | lookup_table_dequant | paddle/fluid/operators/lookup_table_dequant_op.cc |
| 172 | lookup_table | paddle/fluid/operators/lookup_table_op.cc |
| 173 | lookup_table_grad | paddle/fluid/operators/lookup_table_op.cc |
| 174 | lrn | paddle/fluid/operators/lrn_op.cc<br />paddle/fluid/operators/lrn_op.cu |
| 175 | lrn_grad | paddle/fluid/operators/lrn_op.cc<br />paddle/fluid/operators/lrn_op.cu |
| 176 | lstm | paddle/fluid/operators/lstm_op.cc<br />paddle/fluid/operators/lstm_op.cu.cc |
| 177 | lstm_grad | paddle/fluid/operators/lstm_op.cc<br />paddle/fluid/operators/lstm_op.cu.cc |
| 178 | margin_cross_entropy | paddle/fluid/operators/margin_cross_entropy_op.cu |
| 179 | margin_cross_entropy_grad | paddle/fluid/operators/margin_cross_entropy_op.cu |
| 180 | match_matrix_tensor | paddle/fluid/operators/match_matrix_tensor_op.cc |
| 181 | match_matrix_tensor_grad | paddle/fluid/operators/match_matrix_tensor_op.cc |
| 182 | matmul | paddle/fluid/operators/matmul_op.cc |
| 183 | matmul_grad | paddle/fluid/operators/matmul_op.cc |
| 184 | matmul_grad_grad | paddle/fluid/operators/matmul_op.cc |
| 185 | precision_recall | paddle/fluid/operators/metrics/precision_recall_op.cc |
| 186 | minus | paddle/fluid/operators/minus_op.cc |
| 187 | modified_huber_loss | paddle/fluid/operators/modified_huber_loss_op.cc<br />paddle/fluid/operators/modified_huber_loss_op.cu |
| 188 | modified_huber_loss_grad | paddle/fluid/operators/modified_huber_loss_op.cc<br />paddle/fluid/operators/modified_huber_loss_op.cu |
| 189 | ncclAllReduce | paddle/fluid/operators/nccl/nccl_op.cu.cc |
| 190 | ncclBcast | paddle/fluid/operators/nccl/nccl_op.cu.cc |
| 191 | ncclReduce | paddle/fluid/operators/nccl/nccl_op.cu.cc |
| 192 | nce | paddle/fluid/operators/nce_op.cc |
| 193 | nce_grad | paddle/fluid/operators/nce_op.cc |
| 194 | distributed_fused_lamb | paddle/fluid/operators/optimizers/distributed_fused_lamb_op.cc<br />paddle/fluid/operators/optimizers/distributed_fused_lamb_op.cu |
| 195 | dpsgd | paddle/fluid/operators/optimizers/dpsgd_op.cc |
| 196 | ftrl | paddle/fluid/operators/optimizers/ftrl_op.cc<br />paddle/fluid/operators/optimizers/ftrl_op.cu |
| 197 | proximal_gd | paddle/fluid/operators/optimizers/proximal_gd_op.cc<br />paddle/fluid/operators/optimizers/proximal_gd_op.cu |
| 198 | sparse_momentum | paddle/fluid/operators/optimizers/sparse_momentum_op.cc<br />paddle/fluid/operators/optimizers/sparse_momentum_op.cu |
| 199 | partial_concat | paddle/fluid/operators/partial_concat_op.cc<br />paddle/fluid/operators/partial_concat_op.cu |
| 200 | partial_concat_grad | paddle/fluid/operators/partial_concat_op.cc<br />paddle/fluid/operators/partial_concat_op.cu |
| 201 | partial_sum | paddle/fluid/operators/partial_sum_op.cc |
| 202 | partial_sum_grad | paddle/fluid/operators/partial_sum_op.cc |
| 203 | positive_negative_pair | paddle/fluid/operators/positive_negative_pair_op.cc |
| 204 | distributed_lookup_table | paddle/fluid/operators/pscore/distributed_lookup_table_op.cc<br />paddle/fluid/operators/pscore/distributed_lookup_table_op.cu.cc |
| 205 | distributed_push_sparse | paddle/fluid/operators/pscore/distributed_push_sparse_op.cc<br />paddle/fluid/operators/pscore/distributed_push_sparse_op.cu.cc |
| 206 | send_and_recv | paddle/fluid/operators/pscore/send_and_recv_op.cc |
| 207 | pull_box_extended_sparse | paddle/fluid/operators/pull_box_extended_sparse_op.cc<br />paddle/fluid/operators/pull_box_extended_sparse_op.cu |
| 208 | push_box_extended_sparse | paddle/fluid/operators/pull_box_extended_sparse_op.cc<br />paddle/fluid/operators/pull_box_extended_sparse_op.cu |
| 209 | pull_box_sparse | paddle/fluid/operators/pull_box_sparse_op.cc<br />paddle/fluid/operators/pull_box_sparse_op.kps |
| 210 | push_box_sparse | paddle/fluid/operators/pull_box_sparse_op.cc<br />paddle/fluid/operators/pull_box_sparse_op.kps |
| 211 | pull_gpups_sparse | paddle/fluid/operators/pull_gpups_sparse_op.cc<br />paddle/fluid/operators/pull_gpups_sparse_op.cu |
| 212 | push_gpups_sparse | paddle/fluid/operators/pull_gpups_sparse_op.cc<br />paddle/fluid/operators/pull_gpups_sparse_op.cu |
| 213 | pull_sparse | paddle/fluid/operators/pull_sparse_op.cc |
| 214 | push_sparse | paddle/fluid/operators/pull_sparse_op.cc |
| 215 | pull_sparse_v2 | paddle/fluid/operators/pull_sparse_v2_op.cc |
| 216 | push_sparse_v2 | paddle/fluid/operators/pull_sparse_v2_op.cc |
| 217 | push_dense | paddle/fluid/operators/push_dense_op.cc |
| 218 | pyramid_hash | paddle/fluid/operators/pyramid_hash_op.cc |
| 219 | pyramid_hash_grad | paddle/fluid/operators/pyramid_hash_op.cc |
| 220 | quantize_linear | paddle/fluid/operators/quantize_linear_op.cc<br />paddle/fluid/operators/quantize_linear_op.cu |
| 221 | rank_attention | paddle/fluid/operators/rank_attention_op.cc<br />paddle/fluid/operators/rank_attention_op.cu |
| 222 | rank_attention_grad | paddle/fluid/operators/rank_attention_op.cu |
| 223 | rank_loss | paddle/fluid/operators/rank_loss_op.cc |
| 224 | rank_loss_grad | paddle/fluid/operators/rank_loss_op.cc |
| 225 | row_conv | paddle/fluid/operators/row_conv_op.cc<br />paddle/fluid/operators/row_conv_op.cu |
| 226 | row_conv_grad | paddle/fluid/operators/row_conv_op.cc<br />paddle/fluid/operators/row_conv_op.cu |
| 227 | run_program | paddle/fluid/operators/run_program_op.cc<br />paddle/fluid/operators/run_program_op.cu |
| 228 | run_program_grad | paddle/fluid/operators/run_program_op.cc<br />paddle/fluid/operators/run_program_op.cu |
| 229 | sampling_id | paddle/fluid/operators/sampling_id_op.cc<br />paddle/fluid/operators/sampling_id_op.cu<br />paddle/fluid/operators/sampling_id_op_xpu.cc |
| 230 | save_combine_tensor | paddle/fluid/operators/save_combine_op.cc<br />paddle/fluid/operators/save_combine_op.cu |
| 231 | save_combine_vocab | paddle/fluid/operators/save_combine_op.cc<br />paddle/fluid/operators/save_combine_op.cu |
| 232 | save | paddle/fluid/operators/save_op.cc |
| 233 | save_sr | paddle/fluid/operators/save_op.cc |
| 234 | seed | paddle/fluid/operators/seed_op.cc<br />paddle/fluid/operators/seed_op.cu |
| 235 | sequence_concat | paddle/fluid/operators/sequence_ops/sequence_concat_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_concat_op.cu.cc |
| 236 | sequence_concat_grad | paddle/fluid/operators/sequence_ops/sequence_concat_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_concat_op.cu.cc |
| 237 | sequence_conv | paddle/fluid/operators/sequence_ops/sequence_conv_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_conv_op.cu.cc<br />paddle/fluid/operators/sequence_ops/sequence_conv_op_xpu.cc |
| 238 | sequence_conv_grad | paddle/fluid/operators/sequence_ops/sequence_conv_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_conv_op.cu.cc<br />paddle/fluid/operators/sequence_ops/sequence_conv_op_xpu.cc |
| 239 | sequence_enumerate | paddle/fluid/operators/sequence_ops/sequence_enumerate_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_enumerate_op.cu |
| 240 | sequence_erase | paddle/fluid/operators/sequence_ops/sequence_erase_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_erase_op.cu |
| 241 | sequence_expand_as | paddle/fluid/operators/sequence_ops/sequence_expand_as_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_expand_as_op.cu |
| 242 | sequence_expand_as_grad | paddle/fluid/operators/sequence_ops/sequence_expand_as_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_expand_as_op.cu |
| 243 | sequence_expand | paddle/fluid/operators/sequence_ops/sequence_expand_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_expand_op.cu |
| 244 | sequence_expand_grad | paddle/fluid/operators/sequence_ops/sequence_expand_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_expand_op.cu |
| 245 | sequence_pad | paddle/fluid/operators/sequence_ops/sequence_pad_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_pad_op.cu |
| 246 | sequence_pad_grad | paddle/fluid/operators/sequence_ops/sequence_pad_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_pad_op.cu |
| 247 | sequence_reshape | paddle/fluid/operators/sequence_ops/sequence_reshape_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_reshape_op.cu |
| 248 | sequence_reshape_grad | paddle/fluid/operators/sequence_ops/sequence_reshape_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_reshape_op.cu |
| 249 | sequence_reverse | paddle/fluid/operators/sequence_ops/sequence_reverse_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_reverse_op.cu |
| 250 | sequence_scatter | paddle/fluid/operators/sequence_ops/sequence_scatter_op.cc |
| 251 | sequence_scatter_grad | paddle/fluid/operators/sequence_ops/sequence_scatter_op.cc |
| 252 | sequence_slice | paddle/fluid/operators/sequence_ops/sequence_slice_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_slice_op.cu |
| 253 | sequence_slice_grad | paddle/fluid/operators/sequence_ops/sequence_slice_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_slice_op.cu |
| 254 | sequence_softmax | paddle/fluid/operators/sequence_ops/sequence_softmax_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_softmax_op.cu |
| 255 | sequence_softmax_grad | paddle/fluid/operators/sequence_ops/sequence_softmax_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_softmax_op.cu |
| 256 | sequence_unpad | paddle/fluid/operators/sequence_ops/sequence_unpad_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_unpad_op.cu<br />paddle/fluid/operators/sequence_ops/sequence_unpad_op_xpu.cc |
| 257 | sequence_unpad_grad | paddle/fluid/operators/sequence_ops/sequence_unpad_op.cc<br />paddle/fluid/operators/sequence_ops/sequence_unpad_op.cu |
| 258 | share_data | paddle/fluid/operators/share_data_op.cc<br />paddle/fluid/operators/share_data_op.cu |
| 259 | shuffle_channel | paddle/fluid/operators/shuffle_channel_op.cc<br />paddle/fluid/operators/shuffle_channel_op.cu |
| 260 | shuffle_channel_grad | paddle/fluid/operators/shuffle_channel_op.cc<br />paddle/fluid/operators/shuffle_channel_op.cu |
| 261 | similarity_focus | paddle/fluid/operators/similarity_focus_op.cc |
| 262 | soft_relu_grad | paddle/fluid/operators/soft_relu_op.cu |
| 263 | sparse_attention | paddle/fluid/operators/sparse_attention_op.cu |
| 264 | sparse_attention_grad | paddle/fluid/operators/sparse_attention_op.cu |
| 265 | spp | paddle/fluid/operators/spp_op.cc<br />paddle/fluid/operators/spp_op.cu.cc |
| 266 | spp_grad | paddle/fluid/operators/spp_op.cc<br />paddle/fluid/operators/spp_op.cu.cc |
| 267 | stft_grad | paddle/fluid/operators/stft_op.cc |
| 268 | faster_tokenizer | paddle/fluid/operators/string/faster_tokenizer_op.cc |
| 269 | sync_batch_norm | paddle/fluid/operators/sync_batch_norm_op.cu |
| 270 | sync_batch_norm_grad | paddle/fluid/operators/sync_batch_norm_op.cu |
| 271 | sync_batch_norm_coo | paddle/fluid/operators/sync_batch_norm_op.cu |
| 272 | sync_batch_norm_coo_grad | paddle/fluid/operators/sync_batch_norm_op.cu |
| 273 | tdm_child | paddle/fluid/operators/tdm_child_op.cc |
| 274 | tdm_sampler | paddle/fluid/operators/tdm_sampler_op.cc |
| 275 | teacher_student_sigmoid_loss | paddle/fluid/operators/teacher_student_sigmoid_loss_op.cc |
| 276 | teacher_student_sigmoid_loss_grad | paddle/fluid/operators/teacher_student_sigmoid_loss_op.cc |
| 277 | temporal_shift | paddle/fluid/operators/temporal_shift_op.cu |
| 278 | temporal_shift_grad | paddle/fluid/operators/temporal_shift_op.cu |
| 279 | top_k | paddle/fluid/operators/top_k_op.cc |
| 280 | top_k_grad | paddle/fluid/operators/top_k_op.cc |
| 281 | uniform_random_batch_size_like | paddle/fluid/operators/uniform_random_batch_size_like_op.cc<br />paddle/fluid/operators/uniform_random_batch_size_like_op.cu |
| 282 | uniform_random_inplace | paddle/fluid/operators/uniform_random_inplace_op_xpu.cc |
| 283 | uniform_random_inplace_grad | paddle/fluid/operators/uniform_random_inplace_op_xpu.cc |
| 284 | unique_with_counts | paddle/fluid/operators/unique_with_counts_op.cc |
| 285 | unzip | paddle/fluid/operators/unzip_op.cc<br />paddle/fluid/operators/unzip_op.cu |
| 286 | unzip_grad | paddle/fluid/operators/unzip_op.cc<br />paddle/fluid/operators/unzip_op.cu |
| 287 | var_conv_2d | paddle/fluid/operators/var_conv_2d_op.cc |
| 288 | var_conv_2d_grad | paddle/fluid/operators/var_conv_2d_op.cc |
