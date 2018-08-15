package nearestPoint;

import java.util.Arrays;
import java.util.Scanner;


public class NearestPoint{
	private double minDis;
	public double findNearest(double []p , int low ,int high) {
		if(low == high) return minDis;
		if(low + 1 == high) return minDis < Math.abs(p[low]-p[high]) ? minDis : Math.abs(p[low] -p[high]);
		int mid = (low + high) / 2;
		return threeMax(findNearest(p, low, mid),findNearest(p, mid + 1, high),Math.abs(p[mid]-p[mid+1]));
	}
	private double threeMax(double a,double b,double c) {
		return (a<b?a:b)<c?(a<b?a:b):c;
	}
	public static void main(String argv[]) {
		Scanner reader = new Scanner(System.in);
		int n = reader.nextInt();
		if(n <= 1) return;
		double[] p = new double[n];
		for(int i = 0 ; i < p.length ; i++) {
			p[i] = reader.nextDouble();
		}
		Arrays.sort(p);
		NearestPoint point = new NearestPoint();
		point.minDis = Math.abs(p[0] - p[1]);
		double result = point.findNearest(p, 0, p.length-1);
		System.out.println(result);
		
	}
	
}
