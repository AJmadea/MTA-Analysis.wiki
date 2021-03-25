# Parsing Information
There is a nested for loop that loops through each date, each station, and each SCP to calculate the entries and exits.  The starting entry number can be a cumulative total of past entries so the differences of the largest and smallest number should be used to find the accurate amount of entries/exits.  The entries/exits _should_ be increasing (the i^th element should be greater than the i-1 element).  Sometimes the number of entries/exits returns back to 0 within one turnstile (probably as a result of some type of overflow) so the algorithm takes this into consideration.  

The method find_differences(dlist) takes in a list of integers.  If there is a single element in the list, then there's no other number to compare.  The method iterates through the list verifying that each ith element is greater than the element at i-1.  It is common to have a list of numbers that do not follow this order such as:

[1, 2, 6, 2, 5, 7, 0, 2, 6]

The method essentially iterates over each element and finds three lists within this list
1,2,6
2,5,7
and
0,2,6

Calculates the largest - smallest
1,2,6 -> 6 - 1 = 5
2,5,7 -> 7 - 2 = 5
0,2,6 -> 6 - 0 = 6

And then sums and returns the differences
5+5+6 = 16

`def find_differences(dlist):
    
    if len(dlist) <= 1:
        return 0

    diff = 0
    t = [dlist[0]]
    for n in range(0, len(dlist)):
        if t[-1] <= dlist[n]:
            t.append(dlist[n])
        else:
            diff = diff + t[-1] - t[0]
            t.clear()
            t.append(dlist[n])
    if len(t) == 1:
        diff = diff + t[0]
    else:
        diff = diff + t[-1] - t[0]
    return diff`