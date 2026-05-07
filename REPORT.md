# Lab 21 — Evaluation Report

**Học viên**: Mai Tấn Thành — 2A202600127  
**Ngày nộp**: 2026-05-07  
**Submission option**: A (lightweight)

## 1. Setup

- **Base model**: `unsloth/Qwen2.5-3B-bnb-4bit`
- **Dataset**: `5CD-AI/Vietnamese-alpaca-gpt4-gg-translated`, 200 samples
- **Split**: 180 train + 20 eval
- **max_seq_length**: 1024 (p95 = 562, capped/rounded to 1024)
- **GPU**: Tesla T4, ~15 GB VRAM
- **Training cost**: ~$0.07, estimated from 11.85 minutes at $0.35/hour

## 2. Rank Experiment Results

| Rank | Alpha | Trainable Params | Train Time | Peak VRAM | Eval Loss | Perplexity |
|------|-------|------------------|------------|-----------|-----------|------------|
| 8 | 16 | 1,843,200 | 3.92 min | 7.22 GB | 1.5577 | 4.7479 |
| 16 | 32 | 3,686,400 | 4.06 min | 6.62 GB | 1.5161 | 4.5544 |
| 64 | 128 | 14,745,600 | 3.87 min | 8.00 GB | 1.4768 | 4.3790 |

Rank 64 achieved the lowest perplexity, while rank 16 gave a strong balance between quality and efficiency. Rank 8 used the fewest trainable parameters but had the highest perplexity.

## 3. Loss Curve Analysis

The training completed successfully for all three LoRA ranks. The notebook disabled mid-training evaluation to avoid T4 memory issues, so the main quantitative comparison uses final eval loss and perplexity. The results show that increasing rank improved eval loss from r=8 to r=16 and from r=16 to r=64. There was no obvious failure or OOM during training. However, the improvement from r=16 to r=64 was relatively small compared with the 4x increase in trainable parameters.

## 4. Qualitative Comparison

### Example 1
**Prompt**: Giải thích khái niệm machine learning cho người mới bắt đầu.  
**Base**: Gave a general explanation of machine learning as machines learning from data.  
**Fine-tuned (r=16)**: Also explained machine learning clearly, mentioning AI, algorithms, models, and prediction from data.  
**Nhận xét**: Improved slightly in structure and terminology.

### Example 2
**Prompt**: Viết đoạn code Python tính số Fibonacci thứ n.  
**Base**: Started with a recursive solution and basic cases.  
**Fine-tuned (r=16)**: Used an iterative implementation with clearer error handling.  
**Nhận xét**: Improved because the iterative version is more practical.

### Example 3
**Prompt**: Liệt kê 5 nguyên tắc thiết kế UI/UX.  
**Base**: Produced a longer explanation but was somewhat verbose.  
**Fine-tuned (r=16)**: Gave a numbered list with concise principles such as conversion, responsiveness, simplicity, and compatibility.  
**Nhận xét**: Improved format, but some item names were not ideal.

### Example 4
**Prompt**: Tóm tắt sự khác biệt giữa LoRA và QLoRA.  
**Base**: Correctly identified LoRA and QLoRA but the explanation was incomplete.  
**Fine-tuned (r=16)**: Mentioned QLoRA but incorrectly expanded LoRA as “Layer-wise Adaptive Regularization Optimization”.  
**Nhận xét**: Degraded. This is a hallucination and shows that qualitative checks are still necessary.

### Example 5
**Prompt**: Phân biệt prompt engineering, RAG, và fine-tuning.  
**Base**: Explained the three methods but was cut off and not very structured.  
**Fine-tuned (r=16)**: Gave a more fluent explanation of prompt engineering and the relationship to AI tasks.  
**Nhận xét**: Slightly improved wording, but still needs more complete comparison.

## 5. Conclusion về Rank Trade-off

Trong thí nghiệm này, rank 64 cho kết quả perplexity tốt nhất với 4.3790, thấp hơn r=16 là 4.5544 và r=8 là 4.7479. Điều này cho thấy rank cao hơn giúp LoRA adapter có nhiều khả năng biểu diễn hơn, từ đó fit dataset tốt hơn. Tuy nhiên, r=64 cần 14.7 triệu trainable parameters, gấp khoảng 4 lần r=16. Mức cải thiện perplexity từ r=16 lên r=64 chỉ khoảng 0.175, nên lợi ích có dấu hiệu diminishing returns. Với dataset nhỏ 200 samples và GPU T4, tôi sẽ chọn r=16 cho production hoặc bài lab thông thường vì nó cân bằng tốt giữa chất lượng, VRAM, kích thước adapter và chi phí train. Nếu mục tiêu là tối đa chất lượng offline và không quá lo tài nguyên, r=64 là lựa chọn tốt hơn.

## 6. What I Learned

- LoRA rank ảnh hưởng trực tiếp đến số lượng trainable parameters và chất lượng sau fine-tuning.
- Perplexity thấp hơn thường tốt hơn, nhưng cần so sánh cùng chi phí tài nguyên để chọn rank hợp lý.
- Quantitative metrics chưa đủ; qualitative examples vẫn cần thiết vì model có thể hallucinate dù perplexity cải thiện.
