# Welcome to the paths wiki!

'''java
package searchroute;

import java.io.BufferedReader;
import java.io.File;
import java.io.FileNotFoundException;
import java.io.FileReader;
import java.io.IOException;
// JAVA program to print all 
// paths from a source to 
// destination. 
import java.util.ArrayList;
import java.util.HashMap;
import java.util.Iterator;
import java.util.List;
import java.util.Map;
import java.util.StringTokenizer;


// A directed MyGraph using 
// adjacency list representation 
public class MyGraph { 

	// csv file name
	private final String CSV_FILE_NAME = "searchAllPath/data/RouteSample.csv";

	// No. of vertices in MyGraph 
	private int v;

	private int numberOfCounter;

	// adjacency list
	private ArrayList<Integer>[] adjList;

	//hashMapの形式は以下：
	// 0,KYK0010
	// 1,suitokuKyakuNameCommand.java
	private Map<Integer,String> numberToName;	

	//hashMapの形式は以下：
	// KYK0010,0
	// suitokuKyakuNameCommand.java,0
	private Map<String,Integer> nameToNumber;	

	//Listの形式は以下：
	//KYK0010,suitokuKyakuNameCommand.java
	private ArrayList<String>  routeLink;

	public MyGraph() {
	}

	// utility method to initialise
	// adjacency list
	@SuppressWarnings("unchecked")
	private void initAdjList(final int vertices) {
		// initialise vertex count
		this.v = vertices;
		adjList = new ArrayList[v];

		for (int i = 0; i < v; i++) {
			adjList[i] = new ArrayList<>();
		}
	}

	// add edge from u to v
	public void addEdge(final int u, final int v) {
		// Add v to u's list.
		adjList[u].add(v);
	}

	// Prints all paths from
	// 's' to 'd'
	public void printAllPaths(final int s, final int d) {
		final boolean[] isVisited = new boolean[v];
		final ArrayList<Integer> pathList = new ArrayList<>();

		// add source to path[]
		pathList.add(s);

		// Call recursive utility
		printAllPathsUtil(s, d, isVisited, pathList);
	}

	// A recursive function to print
	// all paths from 'u' to 'd'.
	// isVisited[] keeps track of
	// vertices in current path.
	// localPathList<> stores actual
	// vertices in the current path
	private void printAllPathsUtil(final Integer u, final Integer d, final boolean[] isVisited,
			final List<Integer> localPathList) {

		// Mark the current node
		isVisited[u] = true;
		
		if (u.equals(d)) {
			String pathOfStr = "";
			// System.out.println(localPathList);
			Iterator<Integer> iterator = localPathList.iterator();
			while(iterator.hasNext()) {
				pathOfStr = pathOfStr + numberToName.get(iterator.next()) + ",";
			}
			System.out.println(pathOfStr);
			// if match found then no need to traverse more till depth
			isVisited[u] = false;
			return;
		}

		// Recur for all the vertices
		// adjacent to current vertex
		for (final Integer i : adjList[u]) {
			if (!isVisited[i]) {
				// store current node
				// in path[]
				localPathList.add(i);
				printAllPathsUtil(i, d, isVisited, localPathList);

				// remove current node
				// in path[]
				localPathList.remove(i);
			}
		}

		// Mark the current node
		isVisited[u] = false;
	}

	private void readCSV() {

		try {

			final File csv = new File(CSV_FILE_NAME); // CSVデータファイル

			final BufferedReader br = new BufferedReader(new FileReader(csv));
			// 最終行まで読み込む
			String line = "";
			numberOfCounter = 0;
			numberToName = new HashMap<>();
			nameToNumber = new HashMap<>();
			routeLink = new ArrayList<>();
			while ((line = br.readLine()) != null) {

				// 1行をデータの要素に分割
				final StringTokenizer st = new StringTokenizer(line, ",");

				while (st.hasMoreTokens()) {
					String tokenStr = st.nextToken();
					if (!nameToNumber.containsKey(tokenStr)) {
						numberToName.put(numberOfCounter, tokenStr);
						nameToNumber.put(tokenStr,numberOfCounter);
						numberOfCounter ++;
					}
				}
				routeLink.add(line);
			}
			br.close();

		} catch (final FileNotFoundException er) {
			// Fileオブジェクト生成時の例外捕捉
			er.printStackTrace();
		} catch (final IOException er) {
			// BufferedReaderオブジェクトのクローズ時の例外捕捉
			er.printStackTrace();
		}
	}

	// Driver program
	public static void main(final String[] args) {
		// Create a sample MyGraph
		final MyGraph g = new MyGraph();
		g.readCSV();
		g.initAdjList(g.numberOfCounter);
		for (String line : g.routeLink) {
			// 1行をデータの要素に分割
			final StringTokenizer st = new StringTokenizer(line, ",");
			while (st.hasMoreTokens()) {
			int a = g.nameToNumber.get(st.nextToken());
			int b = g.nameToNumber.get(st.nextToken());
			//g.addEdge(g.nameToNumber.get(st.nextToken()), g.nameToNumber.get(st.nextToken()));
			g.addEdge(a, b);
			}
		}
	

		// arbitrary source
		final int s = g.nameToNumber.get("Access02"); //2

		// arbitrary destination
		final int d = g.nameToNumber.get("End"); //14
	
		System.out.println("Following are all different paths from "+s+" to "+d); 
		g.printAllPaths(s, d); 

	} 
} 

// This code is contributed by Himanshu Shekhar. 

'''