These short keynotes include some key points (in my opinion!) and useful links from [Aligning LLMs with Direct Preference Optimization](https://www.youtube.com/watch?v=QXVCqtAZAn4) workshop.

How does DPO differ from RLHF? change the objective and optimizer instead of using RLHF.

Tips on DPO training:
- **Beta:** Focus on small values
- **lr:** start on small values
- **Optimizer:** Adam appears better than RMSProp used in the original paper.
- **Scheduler:** Cosine
- The best SFT model will not always result in the best DPO model.

**Rule of thumb for training data:** ~10K to 100K for SFT training and ~50K on DPO. Also for more strict situation, 10K for SFT and 10K to 20K might be enough.

what has happened after introducing DPO?!
- [KTO: Model Alignment as Prospect Theoretic Optimization](https://arxiv.org/pdf/2402.01306.pdf)
- iterative DPO
- online DPO training

[The N Implementation Details of RLHF with PPO](https://huggingface.co/blog/the_n_implementation_details_of_rlhf_with_ppo)

[The Alignment Handbook](https://github.com/huggingface/alignment-handbook)

[Supervised_fine_tuning_(SFT)_of_an_LLM_using_Hugging_Face_tooling](https://colab.research.google.com/drive/1WNSVtM82oknmzL1QrJlNu--yNaWbp6o9?usp=sharing&utm_campaign=Events%20Follow%20Up&utm_medium=email&_hsmi=293375540&_hsenc=p2ANqtz-8sAWboxhiBI4LOgB8i7qj8WAwioPXwYon3BTVTBLuA4JgMLeo4ZCuRZeb2k8MjJsQcMQyXWd_lt8et13fDRskqyYLCrgQfqg8LhX2R72iK_7UMrbI&utm_content=293375540&utm_source=hs_email)

[Fine-tune a SFT model with direct preference optimization (DPO)](https://colab.research.google.com/drive/1mWiOFBy3zY6OdINEvHN9EPoQ_VIvfFKw?usp=sharing&utm_campaign=Events%20Follow%20Up&utm_medium=email&_hsmi=293375540&_hsenc=p2ANqtz-9xOtFmi-RRstOM50tYKlNcJq7OWQBF-QKrwx7gz8OAajXfDmwUfz6Edc6FMA-YZG0zz0XgZlyOujTcWuc-jQqhPizhDPiVYlFl7_cRnNaakNLPytw&utm_content=293375540&utm_source=hs_email)