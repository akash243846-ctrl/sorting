
# sorting
#include<iostream>
using namespace std;

void selectionsort(int arr[],int n)
{
    for(int i=0;i<n;i++)
    {
        int minindex = i;
    for(int j = i+1;j<n;j++)
    {
        if(arr[j]<arr[minindex])
        {
            minindex = j;
        }
    }
    int temp = arr[minindex];
    arr[minindex] = arr[i];
    arr[i]= temp;
    }
}
int main()
{
    int n;
    cout << "enter number of elements";
    cin >> n;
    int arr[n];
    cout << "enter elements";
    for(int i =0;i<n;i++)
    {

        cin >> arr[i];


    }
    selectionsort(arr,n);
    cout << "sorted array";
    for(int i =0;i<n;i++)
    {
        cout << arr[i] << " ";
    }
    return 0;
}

