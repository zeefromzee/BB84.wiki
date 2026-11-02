\documentclass{article}
% \documentclass{article}
\usepackage{romannum}
\usepackage{graphicx} % Required for inserting images
\usepackage{braket}
\usepackage{titlesec}
\usepackage{amsmath}
\titlespacing*{\subparagraph}{0 pt}{5.0pt}{0pt}
\usepackage{svg} 
\usepackage{braket}
\usepackage[T1]{fontenc}
\usepackage{lato}    
\usepackage[utf8]{inputenc}
\usepackage{amssymb}
\usepackage{booktabs}
\titleformat{\paragraph}[runin]
  {\normalfont\normalsize}{\theparagraph}{1em}{}
\titleformat{\subparagraph}[runin]
  {\normalfont\normalsize}{\thesubparagraph}{1em}{}
\usepackage{geometry}
\geometry{top=1.7cm, bottom=4cm, left=3.5cm, right=3.5cm}

% Add to your preamble:
\usepackage{tikz}
\usetikzlibrary{arrows.meta, positioning}
 
\setlength{\abovedisplayskip}{4pt}      % space above \[ ... \] equations
\setlength{\belowdisplayskip}{4pt}      % space below \[ ... \] equations
\setlength{\abovedisplayshortskip}{3pt}
\setlength{\belowdisplayshortskip}{2pt}
\setlength{\parskip}{4pt}               % space between paragraphs
% {left indent}{space before}{space after}
\usepackage{graphicx}
\usepackage{float}
\usepackage{placeins}
\title{Decoherence effects in Variational Quantum  Simulation of $\phi^4$ scalar field theory on NISQ Hardware}
\usepackage{graphicx} % Required for inserting images
\usepackage[utf8]{inputenc}
\usepackage{listings}
\usepackage{xcolor}
\usepackage{siunitx}
\usepackage[most]{tcolorbox}
\usepackage{listings}
\usepackage{xcolor}

\lstset{
  language=C,
  basicstyle=\ttfamily\small,
  breaklines=true
}

\newtcolorbox{notebox}[1][Note]{
  breakable,
  colback=gray!8,
  colframe=gray!60,
  fonttitle=\bfseries,
  title=#1
}


\title{BB84}
\author{zee gajjar}
\date{October 2026}


\begin{document}

\maketitle

\section{Introduction}
% This document shall go over the concepts of BB84 protocol for quantum key distribution. This project is made from scratch in C and serves as a learning material for understanding the protocol in detail including various processes associated with it, we have also gone over explanations for each part of this project. This document is divided into different sections depending on the various prototypes including the stages associated with prototypes.

The current cryptographic systems rely on technology that can be broken using a quantum computer, but quantum key distribution i.e., QKD makes use of fundamental physics in order to create a secure environment for sending messages.
BB84 is one of the most popular QKD protocols which allows exchange of messages over larger areas. It utilizes quantum physics principles such as the no cloning theorem and the Heisenberg uncertainty principle. This project was made as analytical approaches for BB84 are well known but implementing from scratch allows us to understand all the assumptions and also calculate/ verify each concept numerically.

The simulator models the full sifted key working of BB84. Alice draws random bits and random bases, Bob measures each qubit in an independently chosen basis, and the two parties keep only the positions where their bases agree. An eavesdropper, Eve, is then placed on the channel between them. To check the implementation against theory, we ran each configuration five times with $n = 10^5$ transmitted bits. The sifted key had a mean length of $49958 \pm 165$ bits, consistent with the expected $n/2$. Without Eve, the quantum bit error rate (QBER) was zero in every run, while under full interception it was $0.2499 \pm 0.0011$, in agreement with the analytical value of $1/4$. All values are given as mean $\pm$ standard deviation over the five runs.

The rest of this document follows the order in which the program was built. Section~2 presents the prototypes, starting with Prototype~I. Stage~I covers bit and basis generation, Bob's measurement and sifting, with the C code for each function . Stage~II adds Eve and the QBER calculation, and compares the runs with and without an eavesdropper. 

\section{Prototypes}
\subsection{Prototype I}
This is the first prototype and we are only going to include here basic features which are included below:
\begin{enumerate}
    \item Stage I: Bits and basis generation with measurement of qubits sent by Alice to Bob, also includes sifting of bases.
    \item Stage II: Eve interception is included in this part and we also understand calculating the QBER i.e, Quantum Bit Error Rate which is averaged over multiple runs. This comprised of both error rate when eve was present and when eve had been absent. 
    \item Stage III: All we add here is channel noise which is the actual QBER and we conclude with results from our runs.
    \end{enumerate}
\subsubsection{Stage 1}
In this part of the program, we have built a basic version of the BB84 protocol which includes Alice and Bob. The Eve interception and error rate calculation is included in detail in the later sections of this document. 


The libraries used here are:
\begin{enumerate}
    \item stdio.h
    \item stdlib.h
    \item time.h
    \end{enumerate}

We shall make use of each of these libraries in order to create our code with maximum efficiency. So, for a basic code, the concepts we must incorporate is Alice selecting her bits, selecting the basis and preparing the state. Sending the state to Bob, after which we do sifting of bases which allows both the sender and receiver which in our case, Alice and Bob to retain all the matching basis while discarding when basis do not match. Eve does not exist at this point in the project and we just want to establish a basic communication line between sender and receiver.

The required code is listed below:

1. Function for random bit generation i.e, Alice's Bits



% Custom style configuration for listings
\lstset{
    language=C,
    basicstyle=\ttfamily\small,
    keywordstyle=\color{blue}\bfseries,
    commentstyle=\color{gray}\itshape,
    stringstyle=\color{purple},
    numbers=left,
    numberstyle=\tiny\color{gray},
    stepnumber=1,
    numbersep=8pt,
    frame=single,
    breaklines=true,
    extendedchars=true,
    literate={˙}{{\textperiodcentered}}1 {◠}{{\textasciicircum}}1 % Handles special emoticon characters safely
}


% \section*{Random Bit Generator Function}

% Below is the C function implementation to generate a sequence of random binary bits:

\begin{lstlisting}
int *bit_gen(int n){
    // seed:
    // unsigned int seed = time(0);
    int *bits = (int*)malloc(n * sizeof(int));

    if(bits == NULL){
        printf("Is empty");
        return NULL;
    }

    for (int i = 0; i < n; i++){
        bits[i] = rand() % 2; // we used mod 2 here so our output would only be 1 or 0
    }
    return bits;
    free(bits);
}
\end{lstlisting}

2. Function for random basis selection: 
\begin{lstlisting}
int *basis_gen(int n){
    // function for random basis selection
    // we shall add all the required basis in this array here
    int basis[] = {0, 90, 45, 135};
    int *results = (int*)malloc(n*sizeof(int));

    if(results == NULL){
        printf("Is empty");
        return NULL;
    }

    int length = sizeof(basis)/ sizeof(basis[0]);
    // srand(time(NULL));
    
    for(int i = 0; i < n; i++){
        int random_ind = rand()% length;
        int random_ele = basis[random_ind];
        results[i] = random_ele;
    }
    return results;
}
\end{lstlisting}

\vspace{0.5em} % Adds a small vertical space before the note
{\small \noindent \textbf{Note:} The required basis we have included in our dynamic array are: \begin{enumerate}
    \item Rectilinear Basis : Bit 0 for horizontal basis i.e., $\ang{0}$,  Bit 1 for vertical basis i.e., $\ang{90}$
    \item Diagonal Basis : Bit 0 as diagonal basis ($\ang{45}$), Bit 1 as anti-diagonal basis ($\ang{135}$)
    
\end{enumerate} It is not essential to incorporate every basis. (This is the asymmetrical BB84 Protocol)
One can define the asymmetrical BB84 Protocol as a quantum key distribution scheme that breaks the typical symmetric basis usage by encoding key bits primarily in the Z basis for efficiency improvements.
It employs biased basis selection and selective test bit allocation to reduce sifting losses and streamline hardware implementation while maintaining rigorous error estimation.}

\vspace{0.5em} % Adds a small vertical space after the note

3. Function for measurement:
\begin{lstlisting}
    int *measure(int *aliceBits, int *aliceAngles, int *bobAngles, int n) {
    int *result = (int*)malloc(n * sizeof(int));
    if (result == NULL) {
        printf("Is empty ˙◠˙");
        return NULL;
    }

    for (int i = 0; i < n; i++) {
        if (basis_of(aliceAngles[i]) == basis_of(bobAngles[i])) {
            result[i] = aliceBits[i];     
        } else {
            result[i] = rand() % 2;  
        }
    }
    return result;
}
\end{lstlisting}

\vspace{0.5em}
\noindent\textbf{Note:} This function calls a small helper, \texttt{basis\_of}. It is very simple, and for those who are curious, it is given below:

\begin{lstlisting}[basicstyle=\ttfamily\small]
int basis_of(int angle) {
    if (angle == 0 || angle == 90) {
        return 0;
    } else {
        return 1;
    }
}
\end{lstlisting}
\vspace{0.5em}

% Finally the main function should look something like this:
% \begin{lstlisting}
%     int main(){
%     srand(time(NULL));
% // Alice generates random bits:
%     int* Alice = bit_gen(13);
%     print_bits(Alice, 13);
%     int *aliceAngles = basis_gen(13);
%     printf("\n");
%     print_bits(aliceAngles, 13);

%     int *bobAngles = basis_gen(13);
%     printf("\n");
%     print_bits(bobAngles, 13);
%     int *Bob_results = measure(Alice , aliceAngles, bobAngles, 13);
%     printf("\n");
%     print_bits(Bob_results, 13);
%     free(bobAngles);
%     free(Alice);
%     free(aliceAngles);
%     free(Bob_results);
%     return 0;
% }
% \end{lstlisting}

% Paste this after the "basis_of" note (end of item 3) and
% REPLACE your current "Finally the main function..." block with the one below.

4. Function for sifting:

Sifting needs to return three things at once: Alice's sifted bits, Bob's sifted bits and the sifted length. A C function can only return one value, so we bundle them in a small struct.

\begin{lstlisting}
typedef struct {
    int *aliceBits;
    int *bobBits;
    int length;
} sifted_key;

sifted_key sift(int *aliceBits, int *bobBits, int *aliceAngles, int *bobAngles, int n) {
    sifted_key s;
    s.aliceBits = NULL;
    s.bobBits = NULL;
    s.length = 0;

    // Pass 1: count the positions where the bases match
    int count = 0;
    for (int i = 0; i < n; i++) {
        if (basis_of(aliceAngles[i]) == basis_of(bobAngles[i])) {
            count++;
        }
    }

    // Nothing matched: return the empty struct
    if (count == 0) {
        return s;
    }

    // Allocate both arrays once, now that the size is known
    s.aliceBits = (int*)malloc(count * sizeof(int));
    s.bobBits = (int*)malloc(count * sizeof(int));
    if (s.aliceBits == NULL || s.bobBits == NULL) {
        free(s.aliceBits);
        free(s.bobBits);
        s.aliceBits = NULL;
        s.bobBits = NULL;
        return s;
    }

    // Pass 2: copy the matching positions
    int j = 0;  // write position in the sifted arrays
    for (int i = 0; i < n; i++) {
        if (basis_of(aliceAngles[i]) == basis_of(bobAngles[i])) {
            s.aliceBits[j] = aliceBits[i];
            s.bobBits[j] = bobBits[i];
            j++;
        }
    }

    s.length = count;
    return s;
}
\end{lstlisting}

The function works in two passes; the sifted length is not known until the bases have been compared, so the first pass only counts the matches. Once the count is known, both arrays are allocated with exactly the right size and the second pass copies the matching positions. The index \texttt{i} walks through all $n$ positions, whereas \texttt{j} only advances when a position is kept, which packs the kept bits together without gaps.

\begin{notebox}
Only the bases are compared, never the bits. In a real run this comparison happens over a public channel, and announcing a basis reveals nothing about the bit that was encoded in it. On average half of the positions survive, so the sifted key has length of about $n/2$.
\end{notebox}

Finally the main function should look something like this:
\begin{lstlisting}
int main(){
    srand(time(NULL));
    int n = 13;

    // Alice generates random bits and bases
    int *Alice = bit_gen(n);
    print_bits(Alice, n);
    int *aliceAngles = basis_gen(n);
    printf("\n");
    print_bits(aliceAngles, n);

    // Bob picks his bases and measures
    int *bobAngles = basis_gen(n);
    printf("\n");
    print_bits(bobAngles, n);
    int *Bob_results = measure(Alice, aliceAngles, bobAngles, n);
    printf("\n");
    print_bits(Bob_results, n);

    // Sifting
    sifted_key key = sift(Alice, Bob_results, aliceAngles, bobAngles, n);
    printf("\nsifted length: %d\n", key.length);
    print_bits(key.aliceBits, key.length);
    printf("\n");
    print_bits(key.bobBits, key.length);
    printf("\n");

    // Free everything at the very end
    free(key.aliceBits);
    free(key.bobBits);
    free(bobAngles);
    free(Alice);
    free(aliceAngles);
    free(Bob_results);
    return 0;
}
\end{lstlisting}

With no eavesdropper and no noise, the two sifted rows printed at the end must be identical. This is the first sanity check of the program.

So, initially we only want to go with 13 bits of data, one could go with any variable length of bits. This was done since it makes it much easier to catch any errors or mistakes that may have been made while creating the program. Also since its a dynamic array, we would want to make sure that there aren't any data leaks. 
\begin{notebox}
It is very non trivial to free the storage from the data/ values that has been stored there after the code is ran as if not done, it could cause data leaks which is something that should be absolutely avoided.


One could make use of the following syntax in order to check for data leaks through there code:

\begin{lstlisting}
    gcc -Wall -g -fsanitize=address bb84.c -o bb84
    ./bb84
\end{lstlisting}
\end{notebox}

The below flowchart encompasses what we have emulated in the project so far and it makes it rather simpler to digest. So, all we have here is Alice selecting the data she wants to send to Bob , random bases have been then selected by both Alice and Bob and then Bob measures the data/ qubits. These bases are then compared where the ones that match are retained while those that are different are then discarded and then at the end we have our final sifted key.

\begin{figure}[H]
\centering
\begin{tikzpicture}[
  node distance=0.7cm and 0.7cm,
  box/.style={rectangle, draw, rounded corners, align=center,
              minimum height=0.9cm, minimum width=2.6cm, font=\small},
  arr/.style={-{Stealth}, thick}
]
  % Preparation
  \node[box] (bits) {Alice: random\\bits};
  \node[box, right=of bits] (ab) {Alice: random\\bases};
  \node[box, right=of ab] (bb) {Bob: random\\bases};
 
  % Measurement and sifting
  \node[box, below=of ab] (meas) {Bob measures\\(\texttt{measure})};
  \node[box, below=of meas] (sift) {Compare bases publicly,\\keep matches (\texttt{sift})};
  \node[box, below=of sift] (key) {Sifted key};
 
  \draw[arr] (bits.south) |- (meas.west);
  \draw[arr] (ab) -- (meas);
  \draw[arr] (bb.south) |- (meas.east);
  \draw[arr] (meas) -- (sift);
  \draw[arr] (sift) -- (key);
\end{tikzpicture}
\caption{Stage 1 of the simulator: key generation, measurement and sifting.}
\label{fig:stage1}
\end{figure}

This concludes the very first stage of our program. 

\subsubsection{Stage II}
Here, we shall include Eve also and make use of its interception on the communication channel in order to truly gauge how our data changes with Eve measuring the qubit and what errors are introduced. We ran our code through multitude of iterations to get a mean value for sifted key length as well as QBER when Eve existed and when Eve interception was absent.

Before we get to the codes, let us understand what Eve interception and QBER even means. Let us assume that Alice wants to send a message to Bob, they have established a communication channel, but there exists a third person Eve that wants to know what message is being shared , eve will try to intercept their channel and in attempts to measure the qubits that are being sent. In real life scenarios, lasers are used to shoot photons that hold some information and if measured, they would instantly loose all data that existed there. So, eve can make use of many laser or photon noise attacks to intercept the channel and measure the photon before it even reaches Bob. But in real life, noise exists so it is hard to distinguish interception from noise. So, a majority of times, a threshold level is created but we will go deeper into this in the upcoming stage, so for now Eve interception is just an external adversary trying to attack the communication channel in order to know about the messages being shared. QBER stands for quantum bit error rate, and these are environmental or hardware error that might have existed or come up due to the photon interacting with environment. 

Now that we get an idea, let us add the required codes now,

1. Function for Eve interception:
\begin{lstlisting}
    int *eve(int *aliceBits, int *aliceAngles, int *bobAngles,int n){

    //  phase 1: picking a random basis
    int *eveAngles = basis_gen(n);

    // phase 2: measure the qubit using random basis
    int *eveMeasured = measure(aliceBits, aliceAngles, eveAngles, n);

    // bob measure eve bits 
    int *Bob_results = measure(eveMeasured, eveAngles, bobAngles, n);    

    free(eveAngles);
    free(eveMeasured);

    return Bob_results;
}
\end{lstlisting}

\begin{notebox}
    A very important thing to note is that Eve here after measuring the Alice qubit, will prepare another qubit in a specific state and resend it to Bob.
\end{notebox}

2. Function for QBER:

\begin{lstlisting}
    double qber(int *a, int *b, int length) {

     // avoid dividing by zero
    if (length == 0){
        return 0.0; 
    }  

    int errors = 0;
    for (int i = 0; i < length; i++) {
        if (a[i]!= b[i]) {   
            errors++;
        }
    }

    return (double)errors / length; // fraction of errors, as a double
}
\end{lstlisting}

Those are our two non trivial functions for this stage, below we have also include another function, which has been AI generated, it is just a very simple report function that summarizes our results. 

3. Report Function:

\begin{lstlisting}
    // report fn created using ai
void report(const char *label, int *aliceBits, int *bobBits,
            int *aliceAngles, int *bobAngles, int n) {
    sifted_key key = sift(aliceBits, bobBits, aliceAngles, bobAngles, n);
    printf("%s: sifted length = %d, QBER = %.4f\n",
        label, key.length, qber(key.aliceBits, key.bobBits, key.length));
    free(key.aliceBits);
    free(key.bobBits);
}
\end{lstlisting}

The main function now, should look something like this:

\begin{lstlisting}
    int main(){
    srand(time(NULL));
    int n = 100000;
    int *Alice1 = bit_gen(n);
    int *aliceAngles1 = basis_gen(n);
    int *bobAngles1 = basis_gen(n);

    int *bobClean = measure(Alice1, aliceAngles1, bobAngles1, n);
    int *bobEve = eve(Alice1, aliceAngles1, bobAngles1, n);

    report("No Eve ", Alice1, bobClean, aliceAngles1, bobAngles1, n);
    report("With Eve", Alice1, bobEve,  aliceAngles1, bobAngles1, n);

    free(bobAngles);
    free(Alice);
    free(aliceAngles);
    free(Bob_results);
    free(key.aliceBits);
    free(key.bobBits);

    return 0;
}
\end{lstlisting}

Let us now look at the results through five consecutive iterations.The data is provided as a tabular format below. We shall also discuss the general implications of the results.

% Add to your preamble:

% (\usepackage{float} is already loaded, needed for [H])

\begin{table}[H]
\centering
\small
\renewcommand{\arraystretch}{1.25}
\caption{Results of five runs with $n = 10^{5}$ transmitted bits.}
\label{tab:stage2-results}
\vspace{0.5em}
\begin{tabular}{c c c c}
\toprule
 &  & \multicolumn{2}{c}{QBER} \\
\cmidrule(lr){3-4}
Run & Sifted length & No Eve & Eve \\
\midrule
1 & 49820 & 0 & 0.2518 \\
2 & 50008 & 0 & 0.2496 \\
3 & 49836 & 0 & 0.2497 \\
4 & 50221 & 0 & 0.2487 \\
5 & 49904 & 0 & 0.2499 \\
\midrule
Mean $\pm$ SD & $49957.8 \pm 164.7$ & $0$ & $0.2499 \pm 0.0011$ \\
Theory & $50000$ & $0$ & $0.25$ \\
\bottomrule
\end{tabular}
 
\vspace{0.6em}
\begin{minipage}{0.85\linewidth}
\footnotesize
\textit{Note:} The sifted length is the same with and without Eve, since Eve does not change which bases agree. SD is the sample standard deviation over the five runs. Theory: sifted length $n/2$; QBER of $0$ without Eve and $1/4$ under full interception.
\end{minipage}
\end{table}
Hence this concludes our stage II of the project!

\subsubsection{Stage III}
In this segment of the project we shall go over the workings of actually implementing channel noise, understand how it affects the communication channel and the difference between the errors induced by adversary and channel noise. We shall also understand where or how this noise comes to exist. We shall also discuss what threshold noise is, how it is calculated and the collective results for it in the simulation we've created.

So far we've seen an adversary intercepting the line and measuring the qubits sent by Alice which causes some levels of noise and disruption depending on the amount of data that has been stolen essentially. But in real life scenarios there could be many reasons for noise to exist and we shall take a look at a few different reasons as to why noise might come to exist in a system.
\begin{enumerate}
    \item Hardware: A piece of electrical component could accumulate noise for many reasons such as hardware imperfections since classically designed are prone to imperfections.
    \item State preparation : This is reiterates our point on hardware noise, when lasers are used to shoot pulses, it can shoot one or more photons, making it vulnerable to Photon number Splitting (PNS) attacks. 

\end{enumerate}



\end{document}
