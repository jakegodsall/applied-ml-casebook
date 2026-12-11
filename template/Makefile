.PHONY: data train report clean

data:
	python src/data.py

train:
	jupyter nbconvert --to notebook --execute --inplace \
		notebooks/01_eda.ipynb \
		notebooks/02_baselines.ipynb \
		notebooks/03_model_comparison.ipynb \
		notebooks/04_tuning.ipynb
	python src/train.py

report:
	jupyter nbconvert --to notebook --execute --inplace \
		notebooks/05_evaluation_and_interpretation.ipynb
	jupyter nbconvert --to html notebooks/05_evaluation_and_interpretation.ipynb \
		--output results/report.html

clean:
	find notebooks/ -name "*.ipynb" -exec jupyter nbconvert --ClearOutputPreprocessor.enabled=True --inplace {} \;
	rm -f results/figures/*.png results/report.html
