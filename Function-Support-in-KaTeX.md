idxA = idxB = idxC = 0

Dopóki idxA < A.legth && idxB < B.length
   Jeśli (A[idxA] < B[idxB]) to 
      Jeśli C[idxC] != A[idxA] to C[++idxC] = A[idxA]
      idxA++
   Jeśli (B[idxB] > A[idxA]) to
      Jeśli C[idxC] != B[idxB] to C[++idxC] = B[idxB]
      idxB++ 


Dopóki idxA < A.length - 1
   C[++idxC] = A[++idA]
Dopóki idxB < B.length - 1
   C[++idxC] = B[++idB]