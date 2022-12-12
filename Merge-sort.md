# Merge sort

+ [Information about algorithm](https://github.com/Nekrut1/Onl3/wiki/_new#information-about-algorithm)
+ [Algorithm complexity](https://github.com/Nekrut1/Onl3/wiki/_new#algorithm-complexity)
+ [Java realization](https://github.com/Nekrut1/Onl3/wiki/_new#java-realization)
+ [Visual working](https://github.com/Nekrut1/Onl3/wiki/_new#visual-working)

## ___Information about algorithm___ 
The merge sort algorithm is based on the divide-and-conquer approach where the bigger or largest chunk of the problem is divided into small subparts and consequently those are divided up till one of such sub-part gets solvable.
Think of it as a recursive algorithm continuously splits the array in half until it cannot be further divided. This means that if the array becomes empty or has only one element left, the dividing will stop, i.e. it is the base case to stop the recursion. If the array has multiple elements, split the array into halves and recursively invoke the merge sort on each of the halves. Finally, when both halves are sorted, the merge operation is applied. Merge operation is the process of taking two smaller sorted arrays and combining them to eventually make a larger one.

## __Algorithm complexity__

| Merge sort    | Complexity    
| ------------- |:-------------:|
| Worst         | O(n log(n))   | 
| Average       | O(n log(n))   |
| Best          | O(n log(n))   |

## __Java realization__

```
import java.util.Arrays;

public class Main {
    public static int[] mergeSort(int[] sortArr) {
        int[] buffer1 = Arrays.copyOf(sortArr, sortArr.length);
        int[] buffer2 = new int[sortArr.length];
        int[] result = mergeSortInner(buffer1, buffer2, 0, sortArr.length);
        return result;
    }

    public static int[] mergeSortInner(int[] buffer1, int[] buffer2, int startIndex, int endIndex) {
        if (startIndex >= endIndex - 1) {
            return buffer1;
        }

        //уже отсортирован
        int middle = startIndex + (endIndex - startIndex) / 2;
        int[] sorted1 = mergeSortInner(buffer1, buffer2, startIndex, middle);
        int[] sorted2 = mergeSortInner(buffer1, buffer2, middle, endIndex);

        //слияние
        int index1 = startIndex;
        int index2 = middle;
        int destIndex = startIndex;
        int[] result = sorted1 == buffer1 ? buffer2 : buffer1;
        while (index1 < middle && index2 < endIndex) {
            result[destIndex++] = sorted1[index1] < sorted2[index2]
                    ? sorted1[index1++] : sorted2[index2++];
        }
        while (index1 < middle) {
            result[destIndex++] = sorted1[index1++];
        }
        while (index2 < endIndex) {
            result[destIndex++] = sorted2[index2++];
        }
        return result;
    }
    public static void main(String args[]) {
        int[] sortArr = {12, 6, 4, 1, 15, 10};
        int[] result = mergeSort(sortArr);
        System.out.println(Arrays.toString(result));
    }
}
```

## __Visual working__
The following diagram shows the complete merge sort process for an example array {10, 6, 8, 5, 7, 3, 4}.
If we take a closer look at the diagram, we can see that the array is recursively divided into two halves until the size becomes 1. Once the size becomes 1, the merge processes comes into action and starts merging arrays back while sorting:

![](https://www.baeldung.com/wp-content/uploads/2018/09/mergesort1.png)




