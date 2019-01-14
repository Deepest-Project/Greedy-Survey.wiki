# Resources
- [arXiv](https://arxiv.org/abs/1506.07285)
- [Youtube, TensorFlow KR 논문읽기 모임](https://youtu.be/oxSrjuspQEs)

# Background
### Gated Recurrent Network (GRU)
GRU is a type of Recurrent Neural Network(RNN). It accepts inputs as x_t and updates its hidden state h_t for each timestep t according to the following formula.
![GRU](https://raw.githubusercontent.com/Deepest-Project/Greedy-Survey/master/Papers/Dynamic%20Memory%20Networks/GRU.png)
x_t is the input vector at timestep t. W, U, and b are learnable parameters. With these values, we calculate z_t, r_t, h_t tilde, and h_t, which are all vectors. A single timestep operation of a GRU can be summarized as h_t = GRU(x_t, h_{t-1}).

Now let us analyze the above mechanism in terms of z_t and r_t with a bit of intuition. Since both are an output of the sigmoid function, they are values between 0 and 1. The intermediate variable r_t, called the reset gate vector, determines how much to retain the previous hidden state. On the other hand variable z_t, called the update gate vector, determines the ratio with which to mix the previous hidden state and the current hidden memory. 

# Introduction
The importance of QA(Question Answering) problems in NLP:
> Most, if not all, tasks in natural language processing can be cast as a question answering problem

Dynamic Memory Network (DMN):
> ... a neural network based framework for general question answering tasks that is trained using raw input-question-answer triplets.

> The DMN first computes a representation for all inputs and the question. The question representation then triggers an iterative process that searches the inputs and retrieves relevant facts. The DMN memory module then reasons over retrieved facts and provides a vector representation of all relevant information to an answer module which generates the answer.

![DMN](https://raw.githubusercontent.com/Deepest-Project/Greedy-Survey/master/Papers/Dynamic%20Memory%20Networks/Model%20Structure.png)

# Dynamic Memory Networks
![DMN detailed](https://raw.githubusercontent.com/Deepest-Project/Greedy-Survey/master/Papers/Dynamic%20Memory%20Networks/Model%20Structure(detail).png)

The forward propagation algorithm is described below for each module.

### Input Module
T_c개의 input sentence를 받아서 truth representation vector로 변환
1. 문장의 단어를 embedded vector로 변환 (pretrained GloVe)
2. 각 문장 뒤에 end-of-sentence 토큰을 붙여 하나로 concatenate
3. h_t = GRU(w_t, h_{t-1}) (h_t in R^{n_H})
4. end-of-sentence 토큰을 만날 때의 h_t를 c_i라고 부름

=> c_1, c_2, cdots, c_{T_c}: T_c개의 벡터를 반환